Long-Term Memory > Cron Job Design Principles > Problem: Locality-Specific Search Tasks: **Core Issue:** Broad web searches for locality-specific tasks (concerts in Hong Kong, weather in Singapore, events in Tokyo) return noisy, conflicting results because:
§
Long-Term Memory > Cron Job Design Principles > Problem: Locality-Specific Search Tasks: Generic search engines lack locality context
§
Long-Term Memory > Cron Job Design Principles > Problem: Locality-Specific Search Tasks: Results include cached/outdated data, old articles mentioning the date
§
Long-Term Memory > Cron Job Design Principles > Problem: Locality-Specific Search Tasks: No source prioritization for local authority
§
Long-Term Memory > Cron Job Design Principles > Problem: Locality-Specific Search Tasks: **Solution Principle: Predefined Source Lists by Locality**
§
Long-Term Memory > Cron Job Design Principles > Problem: Locality-Specific Search Tasks: For any locality-specific task, maintain a curated source list:
§
Long-Term Memory > Cron Job Design Principles > Problem: Locality-Specific Search Tasks: **Benefit:** Search only these 5-6 sources → 90% accurate, 10% noise (vs current 60/40).
§
Long-Term Memory > Cron Job Design Principles > Problem: Locality-Specific Search Tasks: ---
§
Long-Term Memory > Cron Job Design Principles > Problem: Data Point Validation (What vs When): **Core Issue:** Search results often conflate dates:
§
Long-Term Memory > Cron Job Design Principles > Problem: Data Point Validation (What vs When): "BIGBANG Feb 7-8" appears in article about 2026 Hong Kong tours, but they're actually March
§
Long-Term Memory > Cron Job Design Principles > Problem: Data Point Validation (What vs When): Results mention multiple events; hard to distinguish which is today
§
Long-Term Memory > Cron Job Design Principles > Problem: Data Point Validation (What vs When): **Current Naive Approach:**
§
Long-Term Memory > Cron Job Design Principles > Problem: Data Point Validation (What vs When): **Better Approach: Temporal + Semantic Validation**
§
Long-Term Memory > Cron Job Design Principles > Problem: Data Point Validation (What vs When): Three-layer filter:
