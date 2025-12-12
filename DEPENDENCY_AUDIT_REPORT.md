# Dependency and Security Audit Report
**Project:** Scriptable F1 Widgets
**Date:** 2025-12-12
**Analyzed Files:**
- F1 Next Race Countdown and Standings.js (84.6 KB)
- Next F1 Race Schedule.js (19.8 KB)

---

## Executive Summary

This Scriptable iOS widget project has **no traditional package dependencies** (no npm, pip, etc.). The widgets rely on external APIs and embedded data. The analysis identified several opportunities for optimization, security improvements, and code maintainability.

---

## 1. External Dependencies Analysis

### API Dependencies
| API Endpoint | Purpose | Status | Security |
|--------------|---------|--------|----------|
| `https://api.jolpi.ca/ergast/f1/` | F1 race data (primary) | ✅ Active | ⚠️ HTTPS (good) |
| `https://raw.githubusercontent.com/timespacedecay/scriptable/refs/heads/main/` | Auto-update URL | ✅ Active | ⚠️ See security notes |

**Findings:**
- ✅ All APIs use HTTPS (secure transport)
- ✅ Proper timeout configured (10 seconds) in Next F1 Race Schedule.js
- ⚠️ F1 Next Race Countdown and Standings.js **lacks timeout configuration** (potential hang risk)
- ℹ️ jolpi.ca API is a community-maintained replacement for the deprecated Ergast API

---

## 2. Security Vulnerabilities

### HIGH Priority Issues

#### 1. **Missing Request Timeout** (F1 Next Race Countdown and Standings.js)
**Location:** Lines 72, 172, 175
**Risk:** Network requests without timeouts can cause widget to hang indefinitely
```javascript
const request = new Request(`https://api.jolpi.ca/ergast/f1/current/drivers.json`);
// ❌ No timeout set
```

**Recommendation:**
```javascript
const request = new Request(`https://api.jolpi.ca/ergast/f1/current/drivers.json`);
request.timeoutInterval = 10; // ✅ Add timeout
```

#### 2. **Auto-Update Security Risk**
**Location:** Next F1 Race Schedule.js:14, 481, 539
**Risk:** Script downloads and executes code from GitHub without integrity verification
```javascript
const UPDATE_URL = "https://raw.githubusercontent.com/timespacedecay/scriptable/refs/heads/main/...";
```

**Risks:**
- If GitHub account is compromised, malicious code could be auto-deployed
- No code signing or hash verification
- Uses `refs/heads/main` (mutable reference) instead of a specific commit hash

**Recommendations:**
1. Add SHA-256 hash verification before executing updated code
2. Consider using immutable Git commit hashes instead of branch refs
3. Add user confirmation before auto-updating (currently requires manual trigger, which is good)
4. Implement code signing or at minimum checksum verification

### MEDIUM Priority Issues

#### 3. **Cache Poisoning Risk**
**Location:** Both files - caching mechanisms
**Risk:** Corrupted or malicious cached data could persist
```javascript
writeCache(cacheFilename, { timestamp: nowMs, data });
```

**Recommendation:**
- Add cache validation (schema checking)
- Implement cache expiration beyond time-based (version-based)
- Add try-catch around cache reads with fallback to fresh fetch

#### 4. **Error Handling Gaps**
**Location:** Various locations
**Risk:** Silent failures could lead to undefined behavior
```javascript
} catch (e) {
    console.log("No valid last check data found, will check for updates");
}
```

**Recommendation:**
- More specific error handling
- User-facing error messages for critical failures
- Fallback UI when data fetch fails

---

## 3. Code Bloat Analysis

### File Size Breakdown

#### F1 Next Race Countdown and Standings.js (84.6 KB)
**Primary bloat source:** Embedded SVG track layouts (lines 17-44)

**Estimated breakdown:**
- Embedded F1 track SVG data: ~60-70 KB (70-83% of file)
- Team colors dictionary: ~0.5 KB
- Track emoji mappings: ~1 KB
- Actual logic: ~13-24 KB

**Issues:**
1. **Massive embedded SVG data** - 24 F1 track layouts embedded as strings
2. **Duplicate network requests** - Driver abbreviation fetched per render
3. **WebView conversion overhead** - SVG→PNG conversion happens at runtime
4. **Inefficient caching** - SVGs are cached as PNGs, but SVG source still embedded

#### Next F1 Race Schedule.js (19.8 KB)
**Status:** ✅ Reasonable size, minimal bloat
- Clean, focused implementation
- No embedded large data structures

### Performance Issues

1. **Runtime SVG Processing** (F1 Next Race Countdown and Standings.js)
   - Every render requires WebView creation for SVG→PNG conversion
   - Heavy memory footprint for WebView instantiation

2. **Redundant API Calls**
   - `getDriverAbbreviation()` function fetches entire driver list just to get one code
   - Should be cached or embedded as a small lookup table

---

## 4. Recommendations

### CRITICAL (Implement Immediately)

1. **Add Request Timeouts to All Network Calls**
   ```javascript
   // Apply to all Request() instances in F1 Next Race Countdown and Standings.js
   request.timeoutInterval = 10;
   ```

2. **Externalize SVG Track Data**
   - Move SVG data to external file(s) or CDN
   - Or use pre-rendered PNG images hosted externally
   - **Estimated savings: 60-70 KB (reduces file by 71-83%)**

   Options:
   - Host PNGs on GitHub repo, fetch as needed
   - Use F1 official track images API (if available)
   - Cache externally fetched images locally

3. **Implement Update Hash Verification**
   ```javascript
   const EXPECTED_HASH = "sha256-..."; // Update with each release
   // Verify downloaded code matches expected hash before executing
   ```

### HIGH Priority

4. **Create Driver Code Lookup Table**
   ```javascript
   const DRIVER_CODES_2024 = {
     "Verstappen": "VER",
     "Hamilton": "HAM",
     // ... etc
   };
   ```
   - Eliminates unnecessary API call
   - Much smaller than full API response
   - Update once per season

5. **Add Comprehensive Error Handling**
   - User-friendly error messages
   - Graceful degradation when APIs fail
   - Validation for cached data structure

6. **Implement Cache Versioning**
   ```javascript
   const CACHE_VERSION = "v2";
   // Invalidate old caches when structure changes
   ```

### MEDIUM Priority

7. **Optimize Caching Strategy**
   - Add stale-while-revalidate pattern
   - Implement ETag support for API requests
   - Add cache compression for large responses

8. **Code Splitting**
   - Consider separating large countdown widget into multiple files
   - Use import/require if Scriptable supports it

9. **Add Data Validation**
   - Validate API responses before caching
   - Schema validation for critical data structures

### LOW Priority

10. **Code Cleanup**
    - Remove commented code (e.g., line 256: `// driverTeamText.minimumScaleFactor = 0.5;`)
    - Consistent error logging strategy
    - Add JSDoc comments for public functions (some already exist - good!)

---

## 5. Estimated Impact

| Change | File Size Reduction | Performance Impact | Security Impact |
|--------|---------------------|-------------------|-----------------|
| Externalize SVG data | -60-70 KB (83%) | ⬆️ Faster load | ➡️ Neutral |
| Add driver code lookup | -minimal | ⬆️ Fewer API calls | ➡️ Neutral |
| Add timeouts | +~50 bytes | ⬆️ Better UX | ⬆️⬆️ High |
| Hash verification | +~200 bytes | ➡️ Minimal | ⬆️⬆️ High |
| Cache validation | +~300 bytes | ⬆️ More reliable | ⬆️ Medium |

**Total potential reduction:** ~60-70 KB (71-83% smaller for large file)

---

## 6. API Dependency Health

### jolpi.ca F1 API
- ✅ Active and responding (verified 2025-12-12)
- ✅ Community-maintained successor to Ergast API
- ⚠️ Consider monitoring for deprecation announcements
- ℹ️ GitHub: https://github.com/jolpica/jolpica-f1

**Recommendation:** Set up monitoring or periodic checks for API availability

### GitHub Raw Content
- ✅ Reliable for static content delivery
- ⚠️ Rate limits apply (60 requests/hour unauthenticated)
- ⚠️ Not intended for production CDN use

---

## 7. Code Quality Observations

### Strengths ✅
- Good use of caching to reduce API calls
- Configurable widget parameters
- Auto-update mechanism (though needs security hardening)
- Clean separation of concerns in smaller widget
- Good JSDoc comments in Next F1 Race Schedule.js
- HTTPS for all external requests

### Weaknesses ⚠️
- Large embedded data in main widget file
- Inconsistent error handling
- Missing request timeouts in larger file
- No data validation on API responses
- Update mechanism lacks security verification

---

## 8. Action Plan

### Phase 1 (Week 1) - Critical Security
- [ ] Add timeouts to all network requests
- [ ] Implement hash verification for updates
- [ ] Add basic error handling for network failures

### Phase 2 (Week 2) - Bloat Reduction
- [ ] Extract SVG data to external source
- [ ] Create driver code lookup table
- [ ] Implement efficient caching for track images

### Phase 3 (Week 3) - Code Quality
- [ ] Add data validation
- [ ] Implement cache versioning
- [ ] Comprehensive error handling
- [ ] Code cleanup and documentation

---

## 9. Alternative Approaches

### Option A: Keep Current Architecture + Quick Fixes
**Pros:** Minimal changes, quick to implement
**Cons:** Still bloated, but secure
- Add timeouts
- Add update verification
- Compress SVG data

### Option B: External Data Storage (Recommended)
**Pros:** Massive size reduction, better maintainability
**Cons:** Requires external hosting setup
- Host track images on GitHub
- Pre-render SVGs to PNGs
- Lazy load images as needed

### Option C: Hybrid Approach
**Pros:** Balance of size and offline capability
**Cons:** More complex implementation
- Keep minimal fallback data
- Fetch additional assets on demand
- Progressive enhancement pattern

---

## Conclusion

The project is **functional and relatively secure** (uses HTTPS, has caching), but has **significant optimization opportunities**:

1. **Security:** Add request timeouts and update verification (CRITICAL)
2. **Bloat:** Externalize 60-70 KB of SVG data (HIGH)
3. **Performance:** Eliminate redundant API calls (HIGH)
4. **Reliability:** Improve error handling (MEDIUM)

**Primary recommendation:** Implement Phase 1 immediately, then proceed with Phase 2 to reduce file size by 71-83%.

---

**Report prepared by:** Claude
**Audit completed:** 2025-12-12
