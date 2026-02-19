## Session & Authentication

### Session Lifecycle

1. **Session Creation:**
   - User visits site
   - No cookie exists
   - `DSession::__construct()` generates UUID
   - Session record created in MySQL
   - Cookie set: `htcatalog=UUID.TIMESTAMP.HASH`

2. **Session Persistence:**
   - User makes subsequent requests
   - Cookie sent with request
   - `DSession::__construct()` reads cookie
   - Session data loaded from MySQL
   - Session extended (expires updated)

3. **Session Data Storage:**
   ```php
   $session->set('country', 'US');      // Store
   $country = $session->get('country'); // Retrieve
   $session->delete('country');         // Remove
   ```

4. **Session Destruction:**
   ```php
   $session->kill(); // Deletes cookie and DB record
   ```

### Authentication System

**Two-Level Authentication:**

1. **Application-Level (VFSession)**
   - Managed by catalog application
   - Stores preferences, search history
   - Cookie: `htcatalog`

2. **HathiTrust-Level (HTStatus)**
   - Managed by Shibboleth SSO
   - Stores institutional affiliation, access rights
   - Cookie: `HTstatus`
   - **Separate authentication system** (not managed by catalog)