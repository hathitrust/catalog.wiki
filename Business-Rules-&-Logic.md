## Business Rules & Logic

### 1. Authorization, Session Context and Access Control for the application

It is implemented in _sys/HTStatus.php_. Its primary purpose is to decode and expose user authentication and authorization details stored in the _HTstatus_ cookie.

1. **User Authentication** 
   - The user authenticates via Shibboleth SSO and it is external to the application.
   - No user management in catalog application

2. **Session Initialization** 

   - In _index.php_ the _HTStatus cookie_ is used to instantiate the object HTStatus. The object properties is set
       defaults for unauthenticated users.
   - HTStatus object storage user details, such as:
       - _institution_code_: The user's home institution.
       - _display_name_: The user's name.
       - _affiliation_: The user's role (e.g., member, imposter, etc.).
       - _auth_type_: The method of authentication (e.g., Shibboleth). 
   - Calculate is the user has _Emergency Temporary Access Service (ETAS)_:
       - the function `determine_emergency_access` check the `x` flag in the cookie to determine if the user has "Emergency Access".
       - The property `$htstatus->emergency_access` is used by RecordUtils to determine if restricted items should be viewable.

3. **Access Control**
 
   HathiTrust's access control model has the responsibility to determine which information will be display to the user. The `$htstatus` object, defined in `index.php` acts as a global singleton used by other services (like `services/Record/RecordUtils.php`). Access control is computed in PHP and passed to the template, so templates do not make decisions, they only display what PHP has already determined the user can see.

For example, `RecordUtils` uses it to check if an item is "held by the user's institution" or if specific roles (like `resourceSharing`) are active, which directly dictates whether full-text links are displayed to the user.

`HTStatus.php` manages search behavior and result labels based on user authentication and authorization. It dynamically expands "Full Text" results to include temporarily accessible items, such as via ETAS, based on `$htstatus`.

**Scenario 1: Modifying the "Full Text" Facet Filter (Search Logic)**

   When a user selects the "Full text" facet in the search interface, $htstatus is used to intercept and rewrite the Solr query to include restricted items that the user is authorized to see.

  - File: `sys/Solr.php`
  - Method: `filterComponents` and `fulltext_filter_add_etas_or_resource_sharing`
  - Mechanism:
    
    1. The code checks if the user is filtering by `ht_availability: "Full text"`.
    2. It accesses the global `$htstatus` object.
    3. If `$htstatus->emergency_access` or `resourceSharing` is active, it virtually "rewrites" the definition of "Full text" for that query.
    4. It appends an OR clause to the Solr filter to include items held by the user's institution (`print_holdings:<institution_code>`).

**Scenario 2: Labeling Individual Results (Display Logic)**

   `$htstatus` is used to determine the specific access level for each individual record returned, enabling the "Emergency Access" labels and full-text links.

  - File: `services/Record/RecordUtils.php`
  - Method: `ht_link_data_from_json`
  - Mechanism: 
   
    1. For every search result, `RecordUtils` calculates display flags.
    2. It uses `$htstatus->emergency_access` combined with the record's holdings via `is_held_by_user_institution` (which checks `$htstatus->institution_code`).
    3. It sets the `is_emergency_access` flag on the result object.
    4. The Smarty templates (e.g., `view.tpl`, `list-list.tpl`) use this flag to render the appropriate label and effectively authorize the click-through.

### 2. Search components

Find [here](https://hathitrust.atlassian.net/wiki/spaces/HAT/pages/2641395716/FTS+Catalog+search+operators) user-focused instructions for searching in Full Text Search and Catalog Search.

The Search module begins on `index.php`, with all implementation details in `sys/Solr.php`, in the `simplesearch()` function. On [this Miro board](https://miro.com/app/board/uXjVGYtwt4U=/?moveToWidget=3458764653213959185&cot=14), you'll find a helpful overview of how user input flows through the system and is transformed into a Solr query.

In `services/Search/SearchStructure.php`, a `SearchStructure` object is created to map the UI fields to the Solr fields. The structure is stored in the variable `$ss`. These classes are responsible for extracting from the URL the parameters used to create the Solr query.

```e.g. https://catalog.hathitrust.org/Search/Home?adv=1&setft=true&ft=ft&**lookfor**%5B%5D=table&**type**%5B%5D=all
extract `lookfor`=table and `type`=all. The value in `lookfor` is used to create the `q` parameter of the Solr query.
```
* `type` could be `title, author, subject, ISBN, ISSN, OCL, Publisher, Series title`. 
* `all` is all the fields.

The output of `services/Search/SearchStructure.php` is the variable `$ss` that is used in `sys/Solr.php` to create the Solr query. 

On [this confluence page](https://hathitrust.atlassian.net/wiki/spaces/HAT/pages/4300603404/Catalog+query+inventory#:~:text=Data%20Structure%20and%20Solr%20query), you will see a JSON representation of the PHP array/object created by the SearchStructure class.

See below some examples of the object/array structure in PHP.

```// Sample $ss arrays as produced by _fillFromHash()

// 1) Single-term free-text search (type omitted -> 'all')
$ss1 = array(
    array('all', 'history of science')
);
// $ss1[0][0] == 'all'

// 2) Multi-term search: earlier elements include a boolean, the final element has no boolean
$ss2 = array(
    array('title', 'Quantum Theory', 'and'),
    array('author', 'Planck', 'or'),
    array('all', 'relativity') // last element: no [2]
);
// $ss2[0][0] == 'title'

// 3) Mixed explicit/implicit types; code ensures the last entry's boolean is removed
$ss3 = array(
    array('subject', 'physics', 'and'),
    array('callnumber', 'QA76') // last element only two entries
);
// $ss3[0][0] == 'subject'
```

- ** `sys/Solr.php` has the following responsibilities:**

* Implementing the search module based on the Solr standard parser.

  1. `standard`: The standard search method uses the function `searchArguments` to retrieve the fields from the config file [conf/searchspecs.yaml](https://github.com/hathitrust/catalog/blob/main/conf/searchspecs.yaml) 

  - In the `searchspecs config` file, the searchable fields are defined.
  - The functions `dismaxSearchArguments` and `searchArguments` create the `$args` variable based on the passed `SearchStructure`, `$args` is an array of (key, value) duplex used to build the Solr query. The Solr fields created in these functions are `q` and `qf`

* Updating the `$args` variable, adding all the parameters used to query Solr. See below the format of `args`.

```[ ['qt', null]
,['fl', '*,score']
,['ps', 0]
,['q', '(title_ab:(economy)^25000 OR title_a:(economy)^150…title_top:(economy)^20 OR title_rest:(economy)^1)']
,['fq', 
      [ 
         "NOT ht_rightscode:\"tombstone\"",
         "NOT deleted:\"true\"",
         "ht_availability:\"Full text\""
      ]

]
,['start', 0]
,['rows', '100']
]
```
- The standard query assembly is carried out through the function `standardSearchComponents()`. It consists of two main parts: first, a string-processing pipeline that creates a semantic structure from the user's input, handled by `build_and_or_onephrase()`; and second, the final step of composing the field query, handled by `__buildQueryString()`.

The process to build the Solr query is explained in detail [here](https://github.com/hathitrust/catalog/pull/127/changes#diff-ee4708e946c1209c8f8b944d8a87da6b5cadf30037c1e87923a7eb1fbb605a0f).

However, the end-to-end pipeline consists of the following steps, which are applied sequentially.

**1. Validate the input query (`validateInput` function). **

-  Apply different heuristics to determine whether the input is valid or invalid.
   - Empty query, invalid garbage-only query
   - Unbalanced parentheses, quotes
   - Invalid boost syntax

**2. Clean up invalid queries**

- If the user input is invalid, there are some helpful functions available to remove characters that might cause Solr parser errors or field injection issues. This way, we can ensure everything runs smoothly and safely!

**3. Tokenize valid input queries**

- Based on a regular expression, splits the user search string into tokens. Quoted phrases are preserved as well as other non-space sequences. 
Iterate tokens in order to build `$newWords`. The tokenizer removes lowercase boolean words (`and`, `or`, `not`) if they appear outside quotes, uppercase boolean operators (`AND`, `OR`, `NOT`) are preserved as standalone tokens 

```
tokenizeInput('alpha OR beta'); --> ['alpha', 'OR', 'beta']
tokenizeInput('"table chair"~2 "wood table"~1'); --> ['"table chair"~2', '"wood table"~1']
```

**4. Classify tokens into types: operator, phrase with slop, phrase, wildcard term, fuzzy term, or regular term**

- This is a crucial step for understanding the user's intent and building the appropriate Solr query.
- The classification is based on the token's syntax:
   - If it matches a boolean operator (AND, OR, NOT), classify as 'operator'.
   - If it is a quoted phrase with a slop (e.g. "foo bar"~5), classify as 'phrase_slop'.
   - If it is a quoted phrase without slop (e.g., "foo bar"), classify it as 'phrase'.
   - If it contains wildcard characters (* or ?) and is not a phrase, classify it as 'term_wildcard'.
   - If it contains a fuzzy operator (~ followed by a number) and is not a phrase, classify it as 'term_fuzzy'.
   - Otherwise, classify as a regular term ('term')

For example, see how the following tokens are classified. 
 
   - `'foo' => ['type' => 'term', 'value' => 'foo']`
   - `'AND' => ['type' => 'operator', 'value' => 'AND']`
   - `'"table chair"~2 ==> ['type' => 'phrase_slop', 'value' => ['text' => 'table chair', 'slop' => 2]]`
   - `'qux*' => ['type' => 'term_wildcard', 'value' => 'qux*']`
   - `'title:table~3' => ['type' => 'term_fuzzy', 'value' => 'title:table~3']`

This stage is also relevant to determine which Solr escape escape characters function will be apply. 

**5. Generate the semantic structure used to create the Solr query.**

If the user provide the query `title:nature, and history`, the generated semantic structure looks like follow. 

```   
      // Phrase search
      "onephrase":nature, history, // Remove `and` lowercase boolean 
      // AND search
      "and":"nature, AND history",
      // OR search
      "or":"nature, OR history",
      // The below are the raw flattened versions for debugging and building other query types.
      // As-is search
      "asis":"nature, history",
      // Compressed search
      "compressed":"nature,history",
      // Exactmatcher search
      "exactmatcher":"naturehistory",
      // Start with search
      "emstartswith":"naturehistory*"}"
     
```

**6- Escaped especial characters** 

Find [Here](https://github.com/hathitrust/catalog/pull/127/changes#diff-ee4708e946c1209c8f8b944d8a87da6b5cadf30037c1e87923a7eb1fbb605a0f) the escaping functions implemented as part of this pipeline and where they are used.  

**7- Creating the solr query clauses based on the semantic structure**

The function `__buildQueryString()` helps create the Solr query string by taking into account the weights and the specific Solr query for each searchable field, as defined in the configuration files (`config/searchspecs.yaml`).

- `config/searchspecs` shape: `searchType -> solrField -> [semanticKey, boost]`
- `semanticKey` is one of values built by `build_and_or_onephrase()` (for example `onephrase`, `and`, `or`, `asis`, `exactmatcher`, `emstartswith`) or a special pre-existing key (for example `lcnormalized`, `stdnum`).
- `boost`:
  - numeric = Solr boost exponent (`^N`)
  - `~` = no explicit boost

For example, for the `searchType title`, the definition is: 

```
   `title`
      - `title_ab`: `exactmatcher^25000`
      - `title_a`: `exactmatcher^15000`
      - `titleProper`: `emstartswith^8000`, `onephrase^1200`, `and^120`
      - `title_topProper`: `onephrase^600`, `and^60`
      - `title_restProper`: `onephrase^400`, `and^40`
      - `series`: `onephrase^500`, `and^50`
      - `series2`: `onephrase^500`, `and^50`
      - `title`: `and^30`
      - `title_top`: `and^20`
      - `title_rest`: `and^1`
```
All these are fields stored in Solr index and are different normalization or decomposition that usually are extracted directly from [MARC 245](https://www.loc.gov/marc/bibliographic/bd245.html) fields. Find on this [Excel](https://docs.google.com/spreadsheets/d/15KbUgi6cj3gdhNlIyuReD9Ng0R9aewWti9PVixCn4QU/edit?gid=1756703267#gid=1756703267) file the list of the field of a record in our Catalog index. 

For example, 
`
245 | 10$a Cancer research :
        $b official organ of the American Association for Cancer Research, Inc.
`
`title_a` = Cancer research :
`title_ab` = Cancer research : official organ of the American Association for Cancer Research, Inc.

`title_a` does not include subtitle and the `title_ab` consist of the Main title + subtitle.

See below how the input query, the weights and the kind of query are integrated to build the end Solr query.

```
[["q","(title_ab:(dannysstory)^25000 OR title_a:(dannysstory)^15000 OR titleProper:(dannysstory*)^8000 OR titleProper:("Danny's story")^1200 OR titleProper:("Danny's story")^120 OR title_topProper:("Danny's story")^600 OR title_topProper:("Danny's story")^60 OR title_restProper:("Danny's story")^400 OR title_restProper:("Danny's story")^40 OR series:("Danny's story")^500 OR series:("Danny's story")^50 OR series2:("Danny's story")^500 OR series2:("Danny's story")^50 OR title:("Danny's story")^30 OR title_top:("Danny's story")^20 OR title_rest:("Danny's story")^1)"],["fq",["NOT ht_rightscode:\"tombstone\"","NOT deleted:\"true\""]],["start",0],["rows",0]]
```

Below, you'll find examples of how the Solr queries look based on the different options available in the user interface — such as `all of these words`, `any of these words`, and `For this exact phrase`.

**For all of the words, title = “Political economy”** 

UI option=all of these words
URL: https://catalog.hathitrust.org/Search/Home?adv=1&setft=true&ft=ft&lookfor%5B%5D=economic+political&type%5B%5D=title
Solr query:
`q = (title_ab:(politicaleconomy)^25000 OR title_a:(politicaleconomy)^15000 OR titleProper:(politicaleconomy*)^8000 OR titleProper:("political economy")^1200 OR titleProper:(political AND economy)^120 OR title_topProper:("political economy")^600 OR title_topProper:(political AND economy)^60 OR title_restProper:("political economy")^400 OR title_restProper:(political AND economy)^40 OR series:("political economy")^500 OR series:(political AND economy)^50 OR series2:("political economy")^500 OR series2:(political AND economy)^50 OR title:(political AND economy)^30 OR title_top:(political AND economy)^20 OR title_rest:(political AND economy)^1)`

**For any of the words, title = “Political economy”**

UI option=any of these words
URL: https://catalog.hathitrust.org/Search/Home?adv=1&setft=true&ft=ft&lookfor%5B%5D=economic+OR+political&type%5B%5D=title
Solr query: 
`q = (title_ab:(politicaloreconomy)^25000 OR title_a:(politicaloreconomy)^15000 OR titleProper:(politicaloreconomy*)^8000 OR titleProper:("political OR economy")^1200 OR titleProper:(political OR economy)^120 OR title_topProper:("political OR economy")^600 OR title_topProper:(political OR economy)^60 OR title_restProper:("political OR economy")^400 OR title_restProper:(political OR economy)^40 OR series:("political OR economy")^500 OR series:(political OR economy)^50 OR series2:("political OR economy")^500 OR series2:(political OR economy)^50 OR title:(political OR economy)^30 OR title_top:(political OR economy)^20 OR title_rest:(political OR economy)^1)
        ))
`

**For this exact phrase, title = “Political economy”**

UI option: this exact phrase
URL: https://catalog.hathitrust.org/Search/Home?adv=1&setft=true&ft=ft&lookfor%5B%5D=%22economic+political%22&type%5B%5D=title
Solr query:
`q = (title_ab:(politicaleconomy)^25000 OR title_a:(politicaleconomy)^15000 OR titleProper:(politicaleconomy*)^8000 OR titleProper:("political economy")^1200 OR titleProper:("political economy")^120 OR title_topProper:("political economy")^600 OR title_topProper:("political economy")^60 OR title_restProper:("political economy")^400 OR title_restProper:("political economy")^40 OR series:("political economy")^500 OR series:("political economy")^50 OR series2:("political economy")^500 OR series2:("political economy")^50 OR title:("political economy")^30 OR title_top:("political economy")^20 OR title_rest:("political economy")^1)
        )
`

On [this confluence page](https://hathitrust.atlassian.net/wiki/spaces/HAT/pages/4300603404/Catalog+query+inventory#:~:text=The%20Solr%20query%20is%20generated%20by%20the%20function%20rawSolrSearch%20in%20Solr.php.) you will see a JSON representation of the final query used on the function `rawSolrSearch` to access to the Solr server.

The function `rawSolrSearch` used the already created connection to the Solr server calling the function `send(args)`, that receives the `$args` parameter to query Solr and returns Solr response through `HTTP_Request2` library. The Solr URL is defined in `conf/solrURL.ini` and the `SolrConnection` class is implemented in `sys/SolrConnection.php`.

**Note**: In `Solr.php` there are some functions and config files that implemented the `edismax` search parser but it is not connected to the current workflow, so it is legacy code.

### 3. Record Display Rules

The logic to display records is split between a base controller (`Record.php`), a utility helper (`RecordUtils.php`), and specific view controllers (e.g., `Holdings.php`, `Details.php`).

**1. General Processing (`Record.php`)**

- Every record view inherits from `Record.php`. The constructor performs the following data preparation for every request:

    - **Record Retrieval**: Fetches the record from Solr using the ID or a "Merged Item Set" (if mergesearch is requested).
         function `getRecord` that call the function `simplesearch` using the same logic explained in the session Search Components.
    - **Redirects**: If the record has only 1 item and the request comes from OCLC, it automatically redirects the user to the handle URL.
    - **Basic Metadata**:
         - **Format/Language**: Extracted directly from Solr fields (format, language).
         - **Subjects**: Iterates through MARC fields 600, 610, 630, 650, 651, 655.
             - LC Subjects: If Indicator 2 is '0'.
             - Other Subjects: All other values.
         - **Editions**: (Currently returns null - legacy support for WorldCat APIs was removed).

    The field `fullrecord` is extracted from Solr and the function `getMarcRecord` implemented in `RecordUtils` uses it to split the MARC 520 fields.

**2. Detailed Display Rules (`RecordUtils.php`)**
This class contains the specific parsing logic used by the controllers:

- **Titles**:
    - Full Title: Concatenates all subfields from `a` to `z` in the `245 field`.
    - Long Title (Used for display): Extracts only subfields `a, b, d, e, f, g, k, n, p` from the `245 field`. It actively cleans trailing punctuation and whitespace.
- **Link Numbers (Identifiers)**:
    - HathiTrust/Google IDs: Extracts `974 $u`. Maps the namespace (e.g., mdp) to a "Google Prefix" (e.g., UOM) defined in a hardcoded array ($ns_google_prefix). Special handling exists for University of California IDs (UCAL).
    - OCLC: Extracts `035 $a` using a regex to match patterns like (oclc), ocm, ocn.
    - ISBN: Extracts `020 $a`, truncating the string at the first space.
- **HathiTrust Availability (Rights)**:
    - Determines if an item is "Full View" based on rights codes (e.g., pd, world, cc).
    - Includes logic for US-specific rights (pdus, icus), checking the user's country session variable.
    - Identifies "Tombstone" records (rights code nobody).

**3. View-Specific Logic**

The `services/Record/` folder contains specific files for different tabs/views. Most delegate the actual rendering to Smarty templates or XSLT:


| View Script | Responsibility | Display Method |
|---|---|---|
| `Home.php`| The default entry point.| Forwards directly to Holdings.php. |
| `Holding.php` | displayed as the "Holdings" tab. | Sets the page title (cleaning trailing punctuation) and renders `view.tpl`. Disables caching. |
| `Export.php` | Export functionality (EndNote, RefWorks). | Outputs raw text/XML headers and content directly (does not use a template). |

**4. Special Logic**

- MDL (Minnesota Digital Library) Records: In Record.php, the code checks MARC field 035 $a. If it starts with sdr-mdl, a flag $mdl is set to 1 and passed to the template. $mdl is checked in the template [interface/themes/firebird/Record/view.summary.tpl](https://github.com/hathitrust/catalog/blob/0c2c8aad7752703b84be8e426d6d09f70ce1f797/interface/themes/firebird/Record/view.summary.tpl#L183). If it's set, it displays the `540 field` ("Use and reproduction note").

### 4. Export Rules


The `services/Search/SearchExport.php` implements the entry point, which serves as the controller responsible for generating and outputting bibliographic records in various citation formats. The Record view (`interface/themes/firebird/Record/view.tpl`) supplies a "Export citation file link that hits `/Search/SearchExport?handpicked=<id>&method=ris`, so the record id and desired format are passed as query parameters. 

```
<a download href="/Search/SearchExport?handpicked={$id|escape:"url"}&amp;method=ris" class="list-group-item list-group-item-action">
   <i class="fa-solid fa-file-export" aria-hidden="true"></i>
  <span>Export citation file</span>
</a>
```

The same logic is exposed via cleaner URLs thanks to the `.htaccess` rewrite

`RewriteRule   ^(Record)/([0-9]+)\.([^/]+)$ index.php?module=Search&action=SearchExport&handpicked=&method= [QSA,L]`, so 
Record/000271011.ris, .json, .xml, .endnote, etc. all map to the same export action with their filename extension becoming the method value (.htaccess:53).

Available citation formats (`services/Record/Export.php`):
- **MARC** (original cataloging record)
  1. function: `displayMARC()` retrieve `fullrecord` field from Solr   --> View HathiTrust Marc record (SearchExport.php)
  2. URL: https://catalog.hathitrust.org/Record/000596326.marc
- **BibTeX** (citation management)
- **EndNote** (citation management) -  `endnoteRIS()`
- **RIS** (citation management)
- **RefWorks** (citation management)
  1. Access via `HTTP_Request` to https://refworks.proquest.com/learn-more/

**How It Is Used**

- **Routing**: `index.php`, the application's main controller, instantiates the requested service class whenever `module=Search` and `action=SearchExport` are set, then calls its `launch()` method; every export request—whether from the `UI link` or rewritten `/Record/*.method` URL—arrives through that same front controller hook.
- **URL Pattern**: 
   * `.../Record/<id>/Export?style=<format>`
   * `.../Search/SearchExport?handpicked=<id>&method=<format>`
   * e.g.
        - http://localhost:8080/Search/SearchExport?handpicked=000332915&method=json
        - http://localhost:8080/Record/000332915.xml

- **Rewrite Rule**: The `.htaccess` file rewrites this path to: `index.php?module=Record&action=Export&id=<id>`, so `index.php` instantiates the Export class (mapping the action "Export" to the class name) and calls its `launch()` method.
- **Inheritance & Setup**: It extends the Record class (`services/Record/Record.php`). When instantiated, it inherits the 
`Record` constructor, which automatically retrieves the bibliographic record from `Solr` using the `id` from the request. This setup populates `$this->record` (raw data) and `$this->marcRecord` (parsed MARC object) before the export logic runs.

**How the Outputs Are Exposed**

The class does not return data to the caller. Instead, it directly outputs content to the HTTP response and terminates execution. `SearchExport::launch()` builds the search backend client, handles the two export sources (`handpicked` IDs or a tagged `tempset`), honors RefWorks callbacks via rfref (`services/Search/SearchExport.php:70‑82`), and enforces the 150-result cap before selecting the method to run. If the method parameter does not name a callable export function, it serves a 403. The class relies on `service/Record/RecordUtils` and the active `SearchStructure` (blank when handpicked or tempset are provided) so every exported item runs through the same MARC-fetch pipeline.

The `SearchExport::launch()` method switches on the style GET parameter to determine the format, instantiated with the parameter `method`.  
Each citation style is driven by a method on `SearchExport: ris/endnote/rfFormat` call `genericRIS()/taggedRecord()` with their respective `YAML configs` so that the `MARC fields` are mapped to the appropriate `tagged` format, and they emit the matching `Content-Type` and `Content-disposition` headers before echoing each record. `SearchExport::taggedRecord()` uses the parsed configs to match MARC tags (special handling for TITLE, ID, RECORDURL, etc.), `_buildformatMap()/bestFormat()` decide preferred formats, and `_buildformatMap()` is populated from those YAML type maps.

_**EndNote (?method=endnote)**_: 

- Sets header: `Content-type: application/x-endnote-refer; charset=UTF-8'` and `Content-disposition: attachment; filename=references.enw`
- Calls `endnote()` to generate and echo an Endnote-formatted string (parsed from `conf/endnote.yaml`).
- Example: 
    * https://catalog.hathitrust.org/Search/SearchExport?handpicked=000332915&method=endnote
    * https://catalog.hathitrust.org/Record/000271011.endnote

_**Ris (?method=ris)**_: 

- Sets header: `'Content-type: application/x-Research-Info-Systems; charset=UTF-8'` and `Content-disposition: attachment; filename=references.ris`
- Calls `ris()` to generate and echo an RIS-formatted string (parsed from `conf/risexport.yaml`).
- Example: 
    * http://catalog.hathitrust.org/Search/SearchExport?handpicked=000332915&method=ris
    * https://catalog.hathitrust.org/Record/000271011.ris

_**RefWorks (?method=refworks)**_:

- Sets header: `'Content-type: text/plain; charset=UTF-8'` and `Content-disposition: attachment; filename=references.rft`
- Calls `refworks()` to generate and echo an Refwoks tagged formatted string (parsed from `conf/refworksFormatExport.yaml`).
- Example: 
    * http://catalog.hathitrust.org/Search/SearchExport?handpicked=000332915&method=rfFormat
    * https://catalog.hathitrust.org/Record/000271011.rfFormat

_**MARC (?method=MARC)**_:

- Sets header: `Content-type: text/html; charset=UTF-8`
- Call marc() that simply echos request's internal full record string (`$this->record['fullrecord']`).
- Example: 
    * http://catalog.hathitrust.org/Search/SearchExport?handpicked=000332915&method=marc
    * https://catalog.hathitrust.org/Record/000271011.marc

_**XML (?method=XML)**_:

- Sets header: `Content-type: text/xml; charset=UTF-8`
- Call xml() to generate the Marc record in XML format.
- Example: 
    * http://catalog.hathitrust.org/Search/SearchExport?handpicked=000332915&method=xml
    * https://catalog.hathitrust.org/Record/000271011.xml

_**JSON (?method=json)**_:

- Sets header: `Content-type: application/json; charset=UTF-8`
- Call json() to generate the Marc record in JSON format.
- Example: 
    * http://catalog.hathitrust.org/Search/SearchExport?handpicked=000332915&method=json
    * https://catalog.hathitrust.org/Record/000271011.json

**Business Rule:** Exports always available (bibliographic data is public)

### 5. Generation record citation 
URL: https://catalog.hathitrust.org/Record/000596326/Cite
Available styles (`services/Record/Cite.php`):
- Create author list for MLA style 
- Create author list for APA style


### 6. Show similar records (`services/Record/Record.php`):

Using the function `getMoreLikeThis` in `Solr.php` to build and run a Solr "more like this" style query for the current record and returns a structured list of similar records. Record.php calls it and assigns the returned `['record']` array to the template as the "Similar Records" result.

**Input**: Takes the current record (usually the full record array/object) and the current record id.

**Process**: 
- Extracts representative fields from the record (title, authors, subjects, possibly isbn/issn or combined text) to use as the seed for similarity.
- Build a Solr query / similarity request
* Constructs a Solr query manually by combining fields extracted from a record. Each field is assigned a specific weight, such as 75 for both the title and author, which influences their importance in the search. These fields are then combined using the OR operator to create an inclusive query. 
* Escapes/quotes literal values (via quoteFilterValue) so user content or record text with \, " or ~ does not break the Lucene query.
* Adds filters such as NOT ht_rightscode:"tombstone", NOT deleted:"true", and excludes the current id (e.g. -id:"000000123").

**Output**:
- Sends the request to Solr, receives JSON results, and maps each hit to a minimal record structure (id, score, title/snippet and possibly other fields). Often returns an array like ['record' => [ ...hit records... ], 'numFound' => N] so callers can use ['record'].

**Business Rule:** For the current record should a list of a Similar records retrieved from Solr.
