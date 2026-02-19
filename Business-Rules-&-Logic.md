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

The Search module begins on `index.php`, with all the implementation details found in sys/Solr.php within the `simplesearch` function. On [this Miro board](https://miro.com/app/board/uXjVGYtwt4U=/?moveToWidget=3458764653213959185&cot=14), you'll find a helpful overview of how user input flows through the system, transforming into a Solr query.

In `services/Search/SearchStructure.php` is created a `SearchStructure` object to maps the UI fields to the Solr fields. The structure is stored on the variable `$ss`. These class is responsible to extract from the URL the parameters used to create the Solr query.

```e.g. https://catalog.hathitrust.org/Search/Home?adv=1&setft=true&ft=ft&**lookfor**%5B%5D=table&**type**%5B%5D=all
extract `lookfor`=table and `type`=all. The value in `lookfor` is use to create the `q` parameter of Solr query.
```
* `type` could be `title, author, subject, ISBN, ISSN, OCL, Publisher, Series title`. `all` is all the fields.

The output of `services/Search/SearchStructure.php` is the variable `$ss` that is used in `sys/Solr.php` to create the Solr query. 

On [this confluence page](https://hathitrust.atlassian.net/wiki/spaces/HAT/pages/4300603404/Catalog+query+inventory#:~:text=Data%20Structure%20and%20Solr%20query) you will see a JSON representation of the PHP array/object created by SearchStructure class.

See below some examples of the object/array structure in PHP.

```// Sample $ss arrays as produced by _fillFromHash()

// 1) Single-term free-text search (type omitted -> 'all')
$ss1 = array(
    array('all', 'history of science')
);
// $ss1[0][0] == 'all'

// 2) Multi-term search: earlier elements include a boolean, final element has no boolean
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

- **`sys/Solr.php` has the following responsibilities:**

* Implementing the search module based on the Solr standard parser.

  1. `standard`: The standard search method uses the function `searchArguments` to retrieve the fields from the config file [conf/searchspecs.yaml](https://github.com/hathitrust/catalog/blob/main/conf/searchspecs.yaml) 

  - In the `searchspecs config` files are defined the searchable fields.
  - The functions `dismaxSearchArguments` and `searchArguments` create the `$args` variable based on the passed `SearchStructure`, `$args` is an array of (key, value) duplex used to build the Solr query. The Solr fields created in these functions are `q` and `qf`
* Updating `$args` variable adding all the parameters used to query Solr. See below the format of `args`.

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
- The function `standardSearchComponents()` is designed to build and structure that prepares the input query to build different kind of Solr queries. Meanwhile, `build_and_or_onephrase()` offers a helpful string processing pipeline that involves different stages, guiding towards the creation of a clear semantic structure used to generate the Solr query.

1. Validate the input query (`validateInput` function). 

-  Apply different heuristics to determine is the input is valid or invalid.
   - Empty query, invalid garbage-only query
   - Unbalanced parentheses, quotes
   - Invalid boost syntax

2. Clean up invalid queries

- If the user input is invalid, there are some helpful functions available to remove characters that might cause Solr parser errors or field injection issues. This way, we can ensure everything runs smoothly and safely!

3. Tokenize valid input queries

- Based on a regular expression splits the user search string into tokens. Quoted phrases are preserving as well as other non-space sequence. 
Iterate tokens in order building `$newWords`. If the current token is exactly `OR`, `AND`, or `NOT` and there is at least one existing token in `$newWords`, the code appends `<OP>` `<nextToken>` to the last entry in `$newWords` and skips the next token (increments `$i`).
Otherwise the token is added as a new element of `$newWords`.

```
tokenizeInput('alpha OR beta'); --> ['alpha', 'OR', 'beta']
tokenizeInput('"table chair"~2 "wood table"~1'); --> ['"table chair"~2', '"wood table"~1']
```

4. Generate the semantic structure used to create the Solr query.

```   
     "onephrase":nature, and history,
      "and":"nature, AND and AND history",
      "or":"nature, OR and OR history",
      "asis":"nature, and history",
      "compressed":"nature,andhistory",
      "exactmatcher":"natureandhistory",
      "emstartswith":"natureandhistory*"}"
     
```

5- Check if there are especial characters in the semantic structure and escaped them. [Here](https://github.com/hathitrust/catalog/blob/main/docs/solr-escaping-definition.md) is a document explaining the Solr Escaping definition implemented on this application.  

The function `__buildQueryString()` helps create the Solr query string by taking into account the weights and the specific Solr query for each searchable field, as defined in the configuration files (`config/searchspecs.yaml`).

For example, for `title_ab` and `title_a` the following weights and kind of query are defined on the config file.

```
title:
  title_ab:
  - [exactmatcher, 25000]
  title_a:
  - [exactmatcher, 15000]
```

See below how the input query, the weights and the kind of query are integrated to build the end Solr query.

```
[["q","(title_ab:(dannysstory)^25000 OR title_a:(dannysstory)^15000 OR titleProper:(dannysstory*)^8000 OR titleProper:("Danny's story")^1200 OR titleProper:("Danny's story")^120 OR title_topProper:("Danny's story")^600 OR title_topProper:("Danny's story")^60 OR title_restProper:("Danny's story")^400 OR title_restProper:("Danny's story")^40 OR series:("Danny's story")^500 OR series:("Danny's story")^50 OR series2:("Danny's story")^500 OR series2:("Danny's story")^50 OR title:("Danny's story")^30 OR title_top:("Danny's story")^20 OR title_rest:("Danny's story")^1)"],["fq",["NOT ht_rightscode:\"tombstone\"","NOT deleted:\"true\""]],["start",0],["rows",0]]
```

Below, you'll find examples of how the Solr queries look based on the different options available in the user interface — such as `all of these words`, `any of these words`, and `For this exact phrase`.

**For all of the words, title = “Political economy”** 

UI option=all of these words
URL: https://catalog.hathitrust.org/Search/Home?adv=1&setft=true&ft=ft&lookfor%5B%5D=**economic+political**&type%5B%5D=title
Solr query:
`q = (title_ab:(politicaleconomy)^25000 OR title_a:(politicaleconomy)^15000 OR titleProper:(politicaleconomy*)^8000 OR titleProper:("political economy")^1200 OR titleProper:(political AND economy)^120 OR title_topProper:("political economy")^600 OR title_topProper:(political AND economy)^60 OR title_restProper:("political economy")^400 OR title_restProper:(political AND economy)^40 OR series:("political economy")^500 OR series:(political AND economy)^50 OR series2:("political economy")^500 OR series2:(political AND economy)^50 OR title:(political AND economy)^30 OR title_top:(political AND economy)^20 OR title_rest:(political AND economy)^1)`

**For any of the words, title = “Political economy”**

UI option=any of these words
URL: https://catalog.hathitrust.org/Search/Home?adv=1&setft=true&ft=ft&lookfor%5B%5D=**economic+OR+political**&type%5B%5D=title
Solr query: 
`q = (title_ab:(politicaloreconomy)^25000 OR title_a:(politicaloreconomy)^15000 OR titleProper:(politicaloreconomy*)^8000 OR titleProper:("political OR economy")^1200 OR titleProper:(political OR economy)^120 OR title_topProper:("political OR economy")^600 OR title_topProper:(political OR economy)^60 OR title_restProper:("political OR economy")^400 OR title_restProper:(political OR economy)^40 OR series:("political OR economy")^500 OR series:(political OR economy)^50 OR series2:("political OR economy")^500 OR series2:(political OR economy)^50 OR title:(political OR economy)^30 OR title_top:(political OR economy)^20 OR title_rest:(political OR economy)^1)
        ))
`

**For this exact phrase, title = “Political economy”**

UI option: this exact phrase
URL: https://catalog.hathitrust.org/Search/Home?adv=1&setft=true&ft=ft&lookfor%5B%5D=**%22economic+political%22**&type%5B%5D=title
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
| `Holding.php` | displayed as the "Holdings" tab. | Sets the page title (cleaning trailing punctuation) and renders `view-holdings.tpl`. Disables caching. |
| `Details.php` | The "MARC View" or "Technical Details". | XSLT Transformation: Loads the full MARCXML and transforms it using `services/Record/xsl/record-marc.xsl`. |
| `Description.php` | Descriptive metadata tab. | Renders `view-description.tpl`. |
| `Subjects.php` | Subject headings tab. | Renders `view-subjects.tpl`. |
| `Export.php` | Export functionality (EndNote, RefWorks). | Outputs raw text/XML headers and content directly (does not use a template). |

**4. Special Logic**

- MDL (Medical Digital Library) Records: In Record.php, the code checks MARC field 035 $a. If it starts with sdr-mdl, a flag $mdl is set to 1 and passed to the template.
- Google Link Generation: The googleLinks variable assigned to the template is a comma-separated string of identifiers generated by getLinkNums.

### 4. Export Rules

The `services/Record/Export.php` file defines the `Export` class, which serves as the controller responsible for generating and outputting bibliographic records in various citation formats.

Available citation formats (`services/Record/Export.php`):
- **MARC** (original cataloging record)
  1. function: `displayMARC()` retrieve `fullrecord` field from Solr 
  2. URL: https://catalog.hathitrust.org/Record/000596326.marc
- **BibTeX** (citation management)
- **EndNote** (citation management) -  `endnoteRIS()`
- **RIS** (citation management)
- **RefWorks** (citation management)
  1. Access via `HTTP_Request` to https://refworks.proquest.com/learn-more/

**How It Is Used**

- **Routing**: The class is invoked by the application's main controller (`index.php`) when a user requests an export URL.
- **URL Pattern**: `.../Record/<id>/Export?style=<format>`
- **Rewrite Rule**: The `.htaccess` file rewrites this path to: `index.php?module=Record&action=Export&id=<id>`, so `index.php` instantiates the Export class (mapping the action "Export" to the class name) and calls its `launch()` method.
- **Inheritance & Setup**: It extends the Record class (`services/Record/Record.php`). When instantiated, it inherits the 
`Record` constructor, which automatically retrieves the bibliographic record from `Solr` using the `id` from the request. This setup populates `$this->record` (raw data) and `$this->marcRecord` (parsed MARC object) before the export logic runs.

**How the Outputs Are Exposed**

The class does not return data to the caller. Instead, it directly outputs content to the HTTP response and terminates execution. The 
`launch()` method switches on the style GET parameter to determine the format:

_**EndNote (?style=endnote)**_: 

- Sets header: Content-type: application/x-inst-for-Scientific-info
- Calls `endnoteRIS()` to generate and echo an RIS-formatted string (parsed from `conf/risexport.yaml`).

_**RefWorks (?style=refworks)**_:

- Acts as a proxy/redirect. 
- It constructs a URL to refworks.com, sends a request using HTTP_Request2, and echos the response body directly to the user.

_**MARC (?style=MARC)**_:

- Simply echos request's internal full record string (`$this->record['fullrecord']`).

_**RefWorks Tagged MARC (?style=REF)**_:

- Sets header: Content-type: text/plain; charset=UTF-8
- Calls `refworksTaggedMarc()` to iterate through the MARC fields and echo them in a specific tagged format.

_**RDF (?style=RDF / default)**_:

- Sets header: Content-type: text/xml
- Uses PHP's `XSLTProcessor` to transform the MARC XML using `services/Record/xsl/record-rdf.xsl` and echos the resulting XML.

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
- Build a Solr MLT / similarity request
* Constructs Solr parameters such as mlt.fl (fields to compare), mlt.mintf, mlt.mindf, mlt.maxqt / rows, and possibly q or qf depending on whether it uses the MoreLikeThis handler or builds a manual similarity query.
* Escapes/quotes literal values (via quoteFilterValue) so user content or record text with \, " or ~ does not break the Lucene query.
* Adds filters such as NOT ht_rightscode:"tombstone", NOT deleted:"true", and excludes the current id (e.g. -id:"000000123").

**Output**:
- Sends the request to Solr, receives JSON results, and maps each hit to a minimal record structure (id, score, title/snippet and possibly other fields).Often returns an array like ['record' => [ ...hit records... ], 'numFound' => N] so callers can use ['record'].

**Business Rule:** For the current record should a list of a Similar records retrieved from Solr.
