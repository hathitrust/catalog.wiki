The codebase contains significant amounts of non-functional legacy VuFind code that should be removed.


## Broken/Non-Functional Code

### Clean up
---------------------------------
**Location**: https://github.com/hathitrust/catalog/blob/main/services/Search/SavePopup.php
**Issue**: This file requires non-existent dependencies `services/MyResearch`
**Action**: Clean up and remove from the Wiki documentation.

---------------------------------
**Location**: https://github.com/hathitrust/catalog/blob/main/services/Search/Reserves.php
**Issue**:`CatalogConnection.php` does not exist in the codebase
**Action**: Clean up

---------------------------------
**Location**: https://github.com/hathitrust/catalog/blob/main/services/Record/Booking.php
**Issue** `CatalogConnection.php` does not exist in the codebase
**Action**: Clean up

---------------------------------
**Location**: https://github.com/hathitrust/catalog/blob/main/services/Search/NewItem.php
**Issue**: `CatalogConnection.php` does not exist in the codebase
**Action**: Clean up 

### To check
---------------------------------
**Location**: https://github.com/hathitrust/catalog/blob/main/sys/User.php
**Issue**: Contains hardcoded UMich-specific authentication and is referenced by `SavePopup.php`, which is broken and should be removed.
**Action**: Clean up? Remove from the Wiki documentation.


Check if it is legacy code
sys/VFUser.php?
**Location:** `index.php:165-200`???


## Undocumented System Classes

The documentation lists some sys/ classes but omits several important ones:

### Documented Classes (in sys/):
- Interface.php
- User.php (with minimal description)
- Translator.php
- VFSession.php
- VFUser.php
- HTStatus.php
- RecordUtils.php (in services/)
- SearchStructure.php (in services/)
- SolrConnection.php
- Solr.php
- GeoIP.php

### Undocumented Classes (in sys/):
- **AuthSpecs.php** - Used to load authentication specs from YAML (referenced in index.php:75)
- **DBH.php** - Database helper
- **JSON.php** - JSON utilities
- **Language.php** - Language/translation utilities (8KB file)
- **LoggingPager.php** - Pagination with logging
- **MergedItemSet.php** - Item set merging logic
- **Normalize.php** - Normalization utilities (large file)
- **QObj.php** - Query object
- **SIP2.php** - SIP2 library protocol client (30KB file, likely unused for HathiTrust)
- **Hathi/** - Directory not documented

## Undocumented Service Actions

### Search Module - Undocumented Actions:
- **Error.php** - Error handling page
- **FAQ.php** - FAQ page (simple template display)
- **History.php** - Search history (uses insecure unserialize on cookie!)
- **OpenSearch.php** - OpenSearch API endpoint
- **Suggest.php** - Autocomplete/suggestions


### Record Module - Undocumented Actions:
- **Cite.php** - Citation display
- **Description.php** - Description display
- **Details.php** - Details display
- **FilterFormat.php** - Format filtering
- **HTID.php** - HathiTrust ID handling
- **Holdings.php** - Holdings display
- **Record.php** - Base record class
- **RecordList.php** - Record list handling
- **RecordObject.php** - Record object
- **Subjects.php** - Subject display
- **TOC.php** - Table of contents display

## Security Issues Discovered --- Critical security vulnerability??

### 1. Insecure Deserialization in History.php

**Location:** `services/Search/History.php:33`

**Code:**
```php
if (isset($_COOKIE['search'])) {
    $search = unserialize($_COOKIE['search']);
```

**Issue:** Unserializing user-controlled data (cookies) is a critical security vulnerability that can lead to:
- Remote code execution
- Object injection attacks
- Arbitrary code execution

**How to fix it?**
Replace unserialize usage with a safe format and validate the contents.
* Prefer JSON: store/parse structured data with json_encode/json_decode and validate types/keys.
* If you must support PHP serialization, use unserialize(..., ['allowed_classes' => false]) and strict validation.
* Better: sign/encrypt cookies (HMAC) to prevent tampering.


### What IS Tested (Playwright):

**Routes with active test coverage:**
- `/Search/Home` - Basic search functionality
- `/Record/{id}` - Record display
- `/Record/{id}.marc` - MARC record display
- `/Record/{id}.xml` - XML/API export

**Features tested:**
- Search results display
- Pagination
- Sorting
- Faceting
- Record page display
- Citation download
- Full-text filtering
- Author links

### What is NOT Tested:

**Search Module:**
- Advanced search (`/Search/Advanced`)
- History (`/Search/History`) - has security issues
- FAQ (`/Search/FAQ`)
- SearchExport (`/Search/SearchExport`)
- Suggest (`/Search/Suggest`)
- OpenSearch (`/Search/OpenSearch`)
- Error (`/Search/Error`)

**Record Module:**
- All actions except Home, Export (citation), and implicit Home actions
- HTID, Holdings, TOC, Subjects, Details, Description, etc.


