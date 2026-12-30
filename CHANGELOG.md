# User Module

## v13.2.2 (unreleased)
 * Czech: "Zapamatovat" on the sign-in page, so the label stays on one line beside the button on a phone
 * [BUG] the heading of the sign-in, registration and password pages is not empty when the site has no name in the current language: it uses the admin theme's site name, which falls back to another language and then to the application's name (JabiruAdmin v13.1.2)

## v13.2.1 (2026-12-30)
 * Czech wording: "Status", "Dědit" for inherited permissions, "Aktivní", and the sign-in page's links without bracketed endings

## v13.2 (2026-12-30)
 * [FEATURE] the module holds its own translation strings, with Czech added; update together with the Translation module v13.2, which no longer carries them

## v13.1 (2026-12-28)
 * [BUG] the edit address of a user or role that does not exist shows the 404 page instead of an empty form

## v13.0 (2026-12-06)
 * JabiruCMS 13: Laravel 13 and PHP 8.5

## AsgardCMS, not released
 * [ADDED] Laravel 5.6 compatibility
 * [CHANGED] Prevents the deletion of the last API token
 * [CHANGED] Prevent users from deleting other users API tokens
 * [CHANGED] Added redirect for standard password change URL

## v3.6.0
 * [CHANGED] Adding a test the user token is correctly generated
 * [CHANGED] Fix creation of an activated user

## v3.5.1
 * [CHANGED] Fix issue 467 id() method checks null instead of false

## v3.4.0
 * [CHANGED] Using new <code>remember</code> method in the <code>CacheUserTokenDecorator</code> class

## v3.2.0
 * [ADDED] Role views (index, create, edit) have been converted to VueJS components, as a SPA
 * [ADDED] User views (index, create, edit) have been converted to VueJS components, as a SPA
 * [ADDED] Adding vuejs component to manage account profile
 * [ADDED] Adding vuejs component to manage account api keys

## v3.1.1
 * [ADDED] Adding new <code>asgard:user:grant-permissions</code> command to grant all module permissions to admin role
 * [ADDED] Adding new <code>asgard:user:remove-permissions</code> command to remove all permissions of given module from roles and users

## v3.1.0
 * [ADDED] Seeding new media.folders permissions on install
 * [CHANGED] Making sure the role slug is unique
 * [CHANGED] Fixed Users Full Name Stored XSS Vulnerability
 * [CHANGED] Explicitly used https to request the users Gravatar icon

## v3.0.0
 * [ADDED] <code>logUserIn</code> on the <code>Authentication</code> interface to log a user object in
 * [CHANGED] <code>AuthorisedApiToken</code> middleware now logs a user in
 * [CHANGED] The user menu item weight has been changed to <code>10</code>.

## v2.6.0
 * [ADDED] New methods on the Sentinel Guard, <code>logout</code> and <code>loginUsingId</code>

## v2.5.0
 * [ADDED] Trigger an event (<code>UserIsUpdating</code>) before a user is updated
 * [ADDED] Trigger an event (<code>RoleIsCreating</code>) before a role is created
 * [ADDED] Trigger an event (<code>RoleIsUpdating</code>) before a role is updated
 * [ADDED] {'Adding a sentinel guard allowing usage of the Auth:': 'facade and native auth related methods'}
 * [CHANGED] Using the @push js stacks over the scripts section
 * [CHANGED] Using the @push css stacks over the styles section
 * [CHANGED] Sidebar is now loaded via the <code>BuildingSidebar</code> hook

## v2.4.0
 * [ADDED] Trigger an event (<code>UserIsCreating</code>) before a user is created, allowing customising its data via listeners
 * [CHANGED] Testing password hashing
 * [CHANGED] Moved the <code>CanFindUserWithBearerToken</code> to the <code>Trait</code> namespace

## v2.3.0
 * [CHANGED] Avoid hashing passwords 2 times with using createWithRoles method, which calls the create() method.

## v2.2.0
 * [ADDED] Create a helper trait to find a user by the given Bearer token <code>CanFindUserWithBearerToken</code>
 * [CHANGED] Loging in the user found via the bearer token. Failsafe if the user isn't set on a revision to use empty string.

## v2.1.0
 * [ADDED] Testing the UserRepository
 * [ADDED] Testing the RoleRepository

## v2.0.0
 * [ADDED] Laravel 5.4 compatibility
 * [ADDED] Added api keys management per user. With API middleware to protect internal APIs and public APIs.
 * [ADDED] <code>Authentication</code> contract has been moved to the User module (from Core Module)
 * [ADDED] Adding hasAccess method on UserInterface to check for given permission(s)
 * [ADDED] Adding a token can middleware to validate API routes for permissions
 * [ADDED] Completely revamped user / role permission UI to allow easy inheritance from role
 * [ADDED] Permissions have a nice label displayed
 * [CHANGED] Using new more flexible way of handle permissions via middleware
 * [CHANGED] Refactor and restructure the permissions to allow inheritance via GUI
 * [CHANGED] Rename the users.php file to config.php
 * [CHANGED] Use Mailable classes from laravel 5.3
 * [REMOVED] Removing Sentry and Usher user providers
 * [REMOVED] Removing laracasts/flash dependency

## v1.18.0
 * [CHANGED] User reset process is now handled by a service class
 * [CHANGED] Using the <code>$router</code> variable over the route helpers

## v1.17.0
 * [ADDED] Adding ability to send a reset password email to user

## v1.16.1
 * [ADDED] Adding method to create a role without triggering the event

## v1.16.0
 * [CHANGED] Fire event on manual user creation

## v1.15.1
 * [CHANGED] Config vars ineffective when instantiating with attributes

## v1.15.0
 * [ADDED] Adding config option to disable the user registration routes
 * [CHANGED] Adding autofocus on the first fields of authentication views

## v1.14.0
 * [ADDED] Adding a wysiwyg settings field.
 * [CHANGED] Removed language files, they are now in the translation module

## v1.13.1
 * [CHANGED] Fixed yaml structure

## v1.13.0
 * [CHANGED] Seeding the Translation module permissions on init

## v1.12.0
 * [CHANGED] New and updated authentication views. <strong>Important If you published the auth views, they need to be re-published</strong>

## v1.11.0
 * [CHANGED] Manual inclusing of iCheck css file has been removed
 * [CHANGED] Use the new datatables way of marking column not sortable

## v1.10.1
 * [CHANGED] Adding the permissions for the Themes part of the workshop Module on initial seed

## v1.10.0
 * [CHANGED] The <code>PermissionManager</code> class has been moved to the User Module
 * [CHANGED] Fixing issue with basic permissions

## v1.9.0
 * [CHANGED] Fixing user manual activation via backend
 * [CHANGED] Removing deprecated code usage
 * [CHANGED] Minor consistency changes

## v1.8.0
 * [ADDED] Added Russian translations
 * [CHANGED] Improving german translations

## v1.7.0
 * [ADDED] Chinese Simplified language
 * [ADDED] Added a <code>UserHasActivatedAccount</code> event

## v1.6.0
 * [ADDED] Dutch and Portuguese language

## v1.5.0
 * [ADDED] Spanish translations

## v1.4.0
 * [CHANGED] Default fallback user provider set to Sentinel

## v1.3.1
 * [CHANGED] Fixing user update for sentinel

## v1.3.0
 * [CHANGED] Use helper functions in controllers
 * [CHANGED] Use manual route definition over the route resource shortcut

## v1.2.0
 * [ADDED] Set the user fillable fields dynamically from the user configuration file

## v1.1.0
 * [ADDED] Adding the loginNames property on the Sentinel User entity
 * [ADDED] Adding configuration to setup which login column names to use
 * [CHANGED] Cleaning up <code>composers.php</code> file

## v1.0.11
 * [ADDED] Added a UserWasUpdated event
 * [ADDED] Added a RoleWasUpdated event
 * [ADDED] Flushing sidebar cache when user or role was updated

## v1.0.10
 * [CHANGED] Fixing datatable

## v1.0.9
 * [CHANGED] Changing index views ordering of columns

## v1.0.8
 * [CHANGED] Sentinel - checking if user is logged in before checking for permissions

## v1.0.7
 * [CHANGED] Remove the Authentication contract injection from the AuthController

## v1.0.6
 * [CHANGED] Make the UsernameViewComposer independent

## v1.0.5
 * [CHANGED] Fix the hasAccess method on the sentry implementation

## v1.0.4
 * [ADDED] Using new sidebar extender class
 * [REMOVED] Old SidebarViewComposer

## v1.0.3
 * [ADDED] Implementing the new <code>id</code> method on Sentry and Sentinel Authentication implementations

## v1.0.2
 * [CHANGED] Adding changelog file

## v1.0.1
 * [CHANGED] Using tagged versions of modules

## v1.0.0
 * [CHANGED] Initial release
