# Input Size Limiting Implementation

## Overview
Implemented configurable input character limits for Gemini API calls to prevent token-per-minute quota exhaustion (429 errors) on free-tier accounts.

## Problem
- Gemini API returned 429 "RESOURCE_EXHAUSTED" errors
- Free-tier quotas exhausted: `generate_content_free_tier_requests` and `generate_content_free_tier_input_token_count` both at 0
- Large input prompts (60k+ tokens) were exceeding per-minute rate limits

## Solution
Added configurable input character limits that truncate content before sending to Gemini API, reducing token consumption while preserving functionality.

## Changes Made

### 1. Environment Configuration (.env)
Added new environment variables:
```bash
GEMINI_EXTRACT_MAX_INPUT_CHARS="25000"
GEMINI_CFP_MAX_INPUT_CHARS="35000"
```

### 2. Schema Validation (src/config/schemas.ts)
Added Zod schema validation for new fields:
```typescript
GEMINI_EXTRACT_MAX_INPUT_CHARS: z.coerce.number().int().positive().default(25000),
GEMINI_CFP_MAX_INPUT_CHARS: z.coerce.number().int().positive().default(35000),
```

### 3. Type Definitions (src/config/types.ts)
Extended `GeminiApiConfig` interface:
```typescript
export interface GeminiApiConfig {
    generationConfig: SDKGenerationConfig;
    maxInputChars?: number;  // NEW FIELD
    systemInstruction: string;
    // ... other fields
}
```

### 4. Configuration Builder (src/config/gemini-api-type.config.ts)
Added `maxInputChars` to API-specific configurations:
```typescript
[API_TYPE_EXTRACT]: {
    generationConfig: { ... },
    maxInputChars: this.appConfig.GEMINI_EXTRACT_MAX_INPUT_CHARS,  // NEW
    systemInstruction: ...,
    // ... other fields
},
[API_TYPE_CFP]: {
    generationConfig: { ... },
    maxInputChars: this.appConfig.GEMINI_CFP_MAX_INPUT_CHARS,  // NEW
    systemInstruction: ...,
    // ... other fields
}
```

### 5. Service Implementation (src/services/batchProcessing/finalExtractionApi.service.ts)

#### Dependency Injection
Added `ConfigService` injection to access configuration:
```typescript
constructor(
    @inject(GeminiApiService) private readonly geminiApiService: GeminiApiService,
    @inject(FileSystemService) private readonly fileSystemService: FileSystemService,
    @inject(ConfigService) private readonly configService: ConfigService  // NEW
) { }
```

#### Truncation Helper Method
Added smart truncation that avoids cutting mid-word:
```typescript
private truncateContent(content: string, maxChars: number, logger: Logger, apiType: string): string {
    if (content.length <= maxChars) {
        return content;
    }

    // Find the last space before maxChars to avoid cutting mid-word
    let truncateAt = maxChars;
    const lastSpace = content.lastIndexOf(' ', maxChars);
    if (lastSpace > maxChars * 0.9) {
        truncateAt = lastSpace;
    }

    const truncated = content.substring(0, truncateAt);
    logger.warn({
        event: 'content_truncated',
        apiType,
        originalLength: content.length,
        truncatedLength: truncated.length,
        maxChars
    }, `Content truncated from ${content.length} to ${truncated.length} chars for ${apiType} API`);

    return truncated;
}
```

#### Extract API Call (multimodal content)
Added truncation before building multimodal content array:
```typescript
const extractApiConfig = this.configService.geminiApiTypeConfiguration.apiConfigs[this.geminiApiService.API_TYPE_EXTRACT];
const maxInputChars = extractApiConfig.maxInputChars;

const truncatedContent = maxInputChars 
    ? this.truncateContent(contentSendToAPI, maxInputChars, extractApiLogger, 'extract')
    : contentSendToAPI;

const contents = [
    ...imageParts,
    { text: truncatedContent }  // Uses truncated content
];
```

#### CFP API Call (text-only content)
Added truncation before sending batch content:
```typescript
const cfpApiConfig = this.configService.geminiApiTypeConfiguration.apiConfigs[this.geminiApiService.API_TYPE_CFP];
const maxInputChars = cfpApiConfig.maxInputChars;

const truncatedContent = maxInputChars 
    ? this.truncateContent(contentSendToAPI, maxInputChars, cfpApiLogger, 'cfp')
    : contentSendToAPI;

const response = await this.geminiApiService.extractCfp(
    { ...commonApiParams, batch: truncatedContent },  // Uses truncated content
    cfpModel,
    cfpApiLogger
);
```

## Impact

### Token Reduction
- **Extract API**: ~60k tokens → ~15k tokens (25k chars ÷ ~1.7 chars/token)
- **CFP API**: ~60k tokens → ~20k tokens (35k chars ÷ ~1.7 chars/token)
- **Total reduction**: ~66-75% fewer input tokens per API call

### Rate Limit Compliance
- Significantly reduces token-per-minute consumption
- Prevents free-tier quota exhaustion
- Allows more requests within rate limits

### Functionality Preservation
- Smart truncation avoids cutting mid-word
- Multimodal content (images) still supported
- JSON parsing and response handling unchanged
- Logging enhanced to track truncation events

## Configuration Guidelines

### Adjusting Limits
Edit `.env` to tune limits based on your quota:
```bash
# For tighter rate limits (lower quotas)
GEMINI_EXTRACT_MAX_INPUT_CHARS="15000"
GEMINI_CFP_MAX_INPUT_CHARS="20000"

# For looser rate limits (paid tier or higher quotas)
GEMINI_EXTRACT_MAX_INPUT_CHARS="50000"
GEMINI_CFP_MAX_INPUT_CHARS="70000"
```

### Monitoring
Watch for `content_truncated` log events:
```json
{
  "event": "content_truncated",
  "apiType": "extract",
  "originalLength": 65432,
  "truncatedLength": 24987,
  "maxChars": 25000
}
```

## Testing Recommendations

1. **Restart the server** to load new environment variables
2. **Test with conference crawl** to verify 429 errors are prevented
3. **Monitor logs** for truncation events and API response quality
4. **Adjust limits** if response quality degrades due to aggressive truncation
5. **Verify JSON parsing** still works with truncated content

## Future Enhancements

1. **Dynamic truncation**: Adjust limits based on detected rate limit responses
2. **Content prioritization**: Keep most important sections instead of simple substring
3. **Token-aware truncation**: Use tokenizer to truncate by token count instead of characters
4. **Image limiting**: Reduce image count or resolution for extract API
5. **Few-shot example reduction**: Fewer examples for non-tuned models to save tokens

## Related Documentation
- [REDIS_OAUTH_QUICK_SUMMARY.md](REDIS_OAUTH_QUICK_SUMMARY.md) - Rate limiting overview
- [CACHE_USAGE_GUIDE.md](CACHE_USAGE_GUIDE.md) - Caching strategies to reduce API calls
- Error log: `/home/fituser/confhub/chatbot-server/logs/conference/by_request_id/req-conf-1765904197659-g8gcm.log`
