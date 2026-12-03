<h1>3.9 Release Notes</h1>

<!-- wp:genesis-blocks/gb-notice {"noticeTitle":"Warning","noticeBackgroundColor":"#ffdd57"} -->
<div style="color:#32373c;background-color:#ffdd57" class="wp-block-genesis-blocks-gb-notice gb-font-size-18 gb-block-notice" data-id="0eaadb"><div class="gb-notice-title" style="color:#fff"><p>Warning</p></div><div class="gb-notice-text" style="border-color:#ffdd57"><!-- wp:paragraph -->
<p>Elements 3.9 is under release-candidate testing (current version: <code>3.9.1-rc-11</code>) and the final release has not yet been published. The contents of this page are a draft and may change before the final release.</p>
<!-- /wp:paragraph --></div></div>
<!-- /wp:genesis-blocks/gb-notice -->

<!-- wp:heading {"anchor":"h-overview"} -->
<h2 id="h-overview" class="wp-block-heading">Overview</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Elements 3.9 adds per-application profile limits and automatic primary-profile creation, a new way to attach a user's profile to a session by naming an Application instead of an explicit profile, and account linking for the OIDC browser-redirect login flow.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"anchor":"h-highlights"} -->
<h2 id="h-highlights" class="wp-block-heading">Highlights</h2>
<!-- /wp:heading -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Per-application profile limits</strong> — a new <code>maxProfiles</code> setting on <a href="applications">Application</a> bounds how many profiles a user may create for it.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Automatic primary profile creation</strong> — a new <code>autoCreateProfile</code> setting on Application, combined with a new <code>autoCreateProfileApplicationNameOrId</code> field on the user-create/signup request, lets Elements create a user's primary profile for an Application automatically at signup time. See <a href="creating-a-user">Creating a User</a>.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Session creation by Application, including auto-create</strong> — username/password, OAuth2, and OIDC session requests can now pass <code>applicationNameOrId</code> to attach the user's primary profile for that Application, instead of an explicit <code>profileId</code>/<code>profileSelector</code>. If no primary profile exists yet, it's now created automatically, subject to the Application's own <code>autoCreateProfile</code>/<code>maxProfiles</code> settings. See <a href="sessions">Sessions</a>.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Authoritative profile pictures and display-name validation</strong> — new <code>authoritativeProfilePicture</code> and <code>displayNameRegex</code> settings on Application. See <a href="applications">Applications</a>.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Account linking via the OIDC browser-redirect flow</strong> — starting a login attempt while already holding a session now links the resulting external identity to that user instead of creating a new one, with a new <code>confirmToken</code>-gated confirmation step to keep the mutation off the unauthenticated provider callback. See <a href="oidc-login-for-thick-clients-browser-redirect-flow">OIDC Login for Thick Clients</a>.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>TOTP two-factor authentication</strong> — accounts can self-enroll an authenticator app for username/password login, with a system-wide switch to enforce it and one-time recovery codes for a lost device. See <a href="two-factor-authentication">Two-Factor Authentication (TOTP)</a>.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Progress API fixes and a new advance-progress endpoint</strong> — <code>POST /progress</code> and the superuser <code>PUT /progress/{id}</code> path are fixed, and a new <code>POST /progress/{progressId}/advance</code> endpoint lets a Mission opt in to client-driven progress advancement. Reported, diagnosed, and prototyped by community contributor <a href="https://github.com/hobolabsdigital">@hobolabsdigital</a> -- thank you!</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>System-wide password policy</strong> — a new deploy-time regex config gates every password a client submits (signup, password reset, admin-set password, account linking), paired with a human-readable description shown in the validation error. See below.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Stale Datastore/Mapper fix on Element (re)deploy</strong> — a singleton that captured Elements' shared Mongo <code>Datastore</code> could go stale on the next Element (re)deploy; see below.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>CRUD events across nearly every DAO</strong> — create/update/delete events, previously only produced by a handful of DAOs, now cover nearly all of them, making it practical to build audit logging and similar cross-cutting Elements. See <a href="events">Events</a>.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Opt-in Guice PRODUCTION stage for injectors</strong> — every Guice injector in the platform (per-Element, jetty-ws itself, the <code>migrate</code>/<code>setup</code> tools, and more) can now be built with Guice's <code>Stage.PRODUCTION</code> instead of the default <code>Stage.DEVELOPMENT</code>, via a new system property/environment variable. This pairs with the Datastore/Mapper fix above: capturing the shared <code>Datastore</code> in an eager singleton is safe now, so there's no new risk from the earlier construction timing under <code>PRODUCTION</code>. See below.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:heading {"anchor":"h-new-features"} -->
<h2 id="h-new-features" class="wp-block-heading">New Features</h2>
<!-- /wp:heading -->

<!-- wp:heading {"level":3,"anchor":"h-per-application-profile-limits-and-auto-create"} -->
<h3 id="h-per-application-profile-limits-and-auto-create" class="wp-block-heading">Per-Application Profile Limits and Auto-Create</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p><code>Application</code> gains two new fields: <code>maxProfiles</code> (defaults to <code>1</code>) caps how many profiles a user may create for that application, and <code>autoCreateProfile</code> (defaults to <code>true</code>) governs whether a user's primary profile is created automatically when requested via <code>autoCreateProfileApplicationNameOrId</code> on user creation. Lowering <code>maxProfiles</code> never affects profiles that already exist -- only new profile creations are gated. Existing applications with no value set for these fields behave as if they were set to the defaults.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3,"anchor":"h-session-creation-by-application"} -->
<h3 id="h-session-creation-by-application" class="wp-block-heading">Session Creation by Application</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Username/password, OAuth2, and OIDC session requests accept a new <code>applicationNameOrId</code> field (an application name or ID). If neither <code>profileId</code> nor <code>profileSelector</code> is specified, Elements resolves the user's primary profile for that application and attaches it to the session. If no primary profile exists yet, one is now created automatically, subject to the same <code>autoCreateProfile</code>/<code>maxProfiles</code> gating as signup-time auto-create, via the same <code>ProfileDao#createSlottedProfile</code> path; if the application can't be resolved, or auto-create isn't configured for it, the session is simply created without a profile.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3,"anchor":"h-account-linking-via-the-oidc-browser-redirect-flow"} -->
<h3 id="h-account-linking-via-the-oidc-browser-redirect-flow" class="wp-block-heading">Account Linking via the OIDC Browser-Redirect Flow</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Starting an OIDC browser-redirect login attempt (<code>POST /oidc/session</code>) while already holding a session now links the resulting external identity to that user, the same way the existing <a href="account-linking">Account Linking</a> endpoints do for a possessed <code>id_token</code>. No new request field is involved; whether an attempt links or creates a new user is decided purely by whether the caller had a session when the attempt was started.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Because the provider's callback that validates the external identity is always an unauthenticated redirect from the identity provider, with no way to confirm it's the same caller that started the attempt, it no longer performs the account-link mutation itself. A new <code>confirmToken</code>, returned only in the original <code>begin()</code> response, gates a new <code>POST /oidc/session/{id}/confirm</code> step that performs it. See <a href="oidc-login-for-thick-clients-browser-redirect-flow">OIDC Login for Thick Clients</a> for the full sequence. This closes a case where a leaked <code>state</code> value, which (unlike the poll <code>id</code>) necessarily passes through the browser and the identity provider, could otherwise have let an attacker permanently link their own external identity to a victim's account.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3,"anchor":"h-authoritative-profile-pictures-and-display-name-validation"} -->
<h3 id="h-authoritative-profile-pictures-and-display-name-validation" class="wp-block-heading">Authoritative Profile Pictures and Display-Name Validation</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p><code>Application</code> gains two more new fields: <code>authoritativeProfilePicture</code> (defaults to <code>false</code>), which when <code>true</code> blocks a user from editing their own profile picture for that application via the REST API (it must be set by backend/Element code instead), and <code>displayNameRegex</code> (optional), a Java regular expression a profile's display name must match for that application -- profile creates/updates with a non-matching display name are rejected. Leave it blank to skip the check.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3,"anchor":"h-totp-two-factor-authentication"} -->
<h3 id="h-totp-two-factor-authentication" class="wp-block-heading">TOTP Two-Factor Authentication</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Any account can now self-enroll an authenticator app (TOTP, RFC 6238) via a new <code>POST /totp/enroll</code> / <code>POST /totp/enroll/confirm</code> pair, receiving a set of one-time recovery codes on confirmation. A new system-wide <code>GET</code>/<code>PUT /totp_configuration</code> switch, off by default, controls whether enrolled accounts are actually challenged at login; enrollment itself is always available regardless of that switch. When enforcement is on, <code>POST /session</code> for an enrolled account returns a new <code>MFA_REQUIRED</code> error carrying a challenge ID instead of completing the login, and a new <code>POST /session/mfa</code> endpoint completes it with a code (or a recovery code). A SUPERUSER-only <code>DELETE /totp/{userId}</code> resets another account's enrollment for the lost-device-and-no-recovery-codes case. See <a href="two-factor-authentication">Two-Factor Authentication (TOTP)</a>.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3,"anchor":"h-progress-api-fixes-and-advance-progress-endpoint"} -->
<h3 id="h-progress-api-fixes-and-advance-progress-endpoint" class="wp-block-heading">Progress API Fixes and Advance-Progress Endpoint</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p><code>POST /progress</code> no longer 400s with <code>"profile - must not be null"</code> when a valid profile is supplied, and the superuser <code>PUT /progress/{id}</code> path no longer rejects every possible request body. Both were reported with full root-cause analysis by community contributor <a href="https://github.com/hobolabsdigital">@hobolabsdigital</a> in <a href="https://github.com/NamazuStudios/elements/issues/2">#2</a> and <a href="https://github.com/NamazuStudios/elements/issues/3">#3</a> -- thank you for the thorough repros and the <code>sequence</code>/<code>currentStep</code> data-model deep-dive.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Mission gains a new <code>authoritative</code> field (defaults to <code>true</code>). A new <code>POST /progress/{progressId}/advance</code> endpoint decrements a Progress's remaining actions, advancing Steps and issuing Rewards as needed -- superusers may always call it, and a regular user may only call it for their own Progress on a Mission explicitly marked <code>authoritative: false</code>. This is the client-driven progress advancement @hobolabsdigital originally prototyped in #3, now gated per-Mission so authoritative-integrity is preserved by default.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3,"anchor":"h-system-wide-password-policy"} -->
<h3 id="h-system-wide-password-policy" class="wp-block-heading">System-Wide Password Policy</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Two new deploy-time configuration values, <code>dev.getelements.elements.password.policy.regex</code> and <code>dev.getelements.elements.password.policy.description</code>, let an operator require passwords to match a regular expression before Elements will accept them. The regex is enforced everywhere a password is accepted or changed by a client: signup, password reset completion, admin-set password, self-service change-password, and email/username-password account linking. It is not applied to server-generated passwords, such as the bootstrap default superuser account or mock/test accounts. See <a href="properties">Properties</a> for the exact keys.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The description value is a plain-text, human-readable explanation of the requirement (e.g. "Password must be at least 4 characters."), returned as part of the error message when a submitted password fails the regex, so a client can surface it directly without parsing the regex itself. The default regex is <code>.{4,}</code> (minimum length only, matching the length of the built-in default superuser password), which is a change from Elements' previous behavior of accepting any non-blank password. Operators are responsible for keeping the regex and its description in sync -- Elements does not attempt to derive one from the other. This is system-wide only; there is no per-application or per-tenant override.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3,"anchor":"h-guice-spi-loading-strategy-escape-hatch"} -->
<h3 id="h-guice-spi-loading-strategy-escape-hatch" class="wp-block-heading">Guice SPI Loading-Strategy Escape Hatch</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>The package-level <code>@GuiceOptions</code> annotation is now wired into <code>GuiceSpiModule</code>, giving third-party Element authors an opt-in escape hatch for the <code>[Guice/ExposedButNotBound]</code> crash that can occur when an exported service has no locally-discovered implementation. Elements that don't declare <code>@GuiceOptions</code> see no behavior change -- the existing bind/expose scanning remains the default <code>LEGACY</code> strategy. Authors can instead declare <code>GUICE_MODULE_ONLY</code> to defer every exported service to their own <code>@GuiceElementModule</code>(s), or <code>STRICT</code> to fail fast at startup with a clear error naming the unbound service instead of Guice's generic crash. See <a href="introduction-to-guice-and-jakarta-in-elements">Introduction to Guice and Jakarta in Elements</a>.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3,"anchor":"h-crud-events-across-nearly-every-dao"} -->
<h3 id="h-crud-events-across-nearly-every-dao" class="wp-block-heading">CRUD Events Across Nearly Every DAO</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Before 3.9, only three DAOs (<code>ElementDeploymentDao</code>, <code>MultiMatchDao</code>, and <code>ReceiptDao</code>) published create/update/delete events. That coverage now extends to nearly every DAO in the system, including profiles, sessions, applications and their configurations, auth schemes, OIDC login attempts and provider configurations, inventory items and item ledger entries, missions and progress, schedules, leaderboards and scores, reward issuances, save data documents, large objects, followers and friends, FCM registrations, smart contracts, vaults and wallets, and more.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Each new event follows the same two-variant pattern already used by the pre-3.9 DAOs and described in <a href="events">Events</a>: a transactional variant carrying a <code>Transaction</code> argument, published immediately as part of the write, and a plain variant published only once the enclosing transaction commits (and dropped entirely if it rolls back). A handful of DAOs expose fewer variants where it matches the entity's actual lifecycle -- for example, <code>ScoreDao</code> fires a single <code>SCORE_CREATED_OR_UPDATED</code> event since scores are always upserted, <code>ItemLedgerDao</code> only fires a created event since ledger entries are immutable, and <code>FriendDao</code> only fires a deleted event since friendships are formed implicitly through mutual follows rather than a direct create call.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>As with all Element events, the authoritative list of event names and their argument types for a given DAO is discoverable at runtime via the CMS's Produced Events screens, or the underlying <code>GET /elements/system</code> and <code>GET /elements/application</code> endpoints; see <a href="events">Events</a> for details.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3,"anchor":"h-opt-in-eager-singleton-construction-guice-stage-production"} -->
<h3 id="h-opt-in-eager-singleton-construction-guice-stage-production" class="wp-block-heading">Opt-In Eager Singleton Construction (Guice Stage.PRODUCTION)</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Every Guice injector in the platform can now be built with <code>Stage.PRODUCTION</code> instead of the default <code>Stage.DEVELOPMENT</code>, controlled by the <code>dev.getelements.elements.guice.stage</code> system property (or the <code>ELEMENTS_GUICE_STAGE</code> environment variable if the property isn't set). Leaving both unset keeps today's <code>DEVELOPMENT</code> behavior everywhere, including for Element injectors -- <code>PRODUCTION</code> is strictly opt-in. A server deployment that wants the benefits below should set <code>dev.getelements.elements.guice.stage=PRODUCTION</code> (or the equivalent environment variable) in its own launch configuration.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>When enabled, two things change for Element authors:</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li>Any service class you mark <code>@Singleton</code> is constructed at Element-load time, not lazily on first use. Previously only bindings explicitly marked <code>.asEagerSingleton()</code> in a Guice module were built eagerly; a plain <code>@Singleton</code> class was left to first use.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>Every binding in your Element's injector is validated up front at load time, so a misconfigured binding fails fast when the Element loads instead of surfacing later at first invocation.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p>This is safe to rely on together with the Datastore/Mapper fix below: injecting the shared <code>Datastore</code> into an eager singleton no longer risks capturing a stale snapshot, since the <code>Datastore</code> you receive is a stable proxy regardless of when it's constructed. If your own service binds another shared, mutable dependency directly (not through a similar proxy or a <code>Provider</code>), review whether earlier eager construction under <code>PRODUCTION</code> stage could now capture a stale reference to it.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3,"anchor":"h-platform-managed-element-executors"} -->
<h3 id="h-platform-managed-element-executors" class="wp-block-heading">Platform-Managed Element Executors</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Elements can now obtain background executors from a platform-managed facility, <code>ElementExecutors</code>, bound in every Element's injector: <code>newScheduledExecutor(name, poolSize)</code> and <code>newExecutor(name)</code> return standard JDK executor types whose threads are named <code>&lt;element&gt;:&lt;executor-name&gt;-&lt;n&gt;</code>. The runtime tracks every executor it vends and shuts them all down automatically when the Element closes, including the hot-reload unload path, logging a single <code>Reaped N executor(s) for element X</code> line. This replaces the hand-rolled "create an executor + remember a close hook" pattern, where one forgotten hook left a zombie executor running against a retired Element generation. See <a href="element-lifecycle-and-background-executors">Element Lifecycle and Background Executors</a>.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"anchor":"h-bug-fixes"} -->
<h2 id="h-bug-fixes" class="wp-block-heading">Bug Fixes</h2>
<!-- /wp:heading -->

<!-- wp:heading {"level":3,"anchor":"h-stale-datastore-mapper-state-on-element-redeploy"} -->
<h3 id="h-stale-datastore-mapper-state-on-element-redeploy" class="wp-block-heading">Stale Datastore/Mapper State on Element Redeploy</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Any singleton that captured the injected Morphia <code>Datastore</code> directly could go stale the moment an Element (re)deploy rebuilt and swapped the shared <code>Datastore</code>/Mapper -- most reliably on every redeploy, since an Element's eager singletons are constructed before its own entities are even registered. The injected <code>Datastore</code> is now a stable proxy that always forwards to whichever instance is live at call time, so holding a reference to it -- in Elements' own internal DAOs, or in a downstream Element's -- is safe by construction.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3,"anchor":"h-iap-receipt-validation-failures-no-longer-silent-500s"} -->
<h3 id="h-iap-receipt-validation-failures-no-longer-silent-500s" class="wp-block-heading">IAP receipt validation failures are no longer silent 500s</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Purchases rejected by the store's verification service (Apple, Google Play, Meta, Oculus, or Steam) previously returned an unexplained <code>500</code> and produced no server-side log at standard log levels, making client-supplied receipt data look like a server fault. Receipt validation failures are now logged at WARN level with the provider's status code. Client-supplied bad data (malformed, blank, or store-rejected purchases) returns <code>400</code>, and store-side verification rejections return <code>502</code> with the provider's status included in the message. See <a href="receipts">Receipts</a>. This fix is also included in the 3.8 patch releases.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3,"anchor":"h-hot-reload-no-longer-degrades-serving"} -->
<h3 id="h-hot-reload-no-longer-degrades-serving" class="wp-block-heading">Hot Reload No Longer Degrades or Freezes Serving</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>A hot reload of a deployed Element could leave the pod serving broken responses after the swap, with failures accumulating across consecutive reloads. Three fixes close the failure chain end to end. The reload path now pre-registers an Element's entity classes with the shared Morphia mapper <strong>before</strong> the new generation's injector builds, so eager singletons no longer resolve entities from the previous generation's classloader (<code>ClassCastException: X cannot be cast to X</code>). Old Jetty handlers now retire at unload time rather than surviving until the new version mounts, closing the window where requests routed to handlers whose classloaders were already closed (<code>NoClassDefFoundError</code> against the Element's own archives). And a deadlock between the runtime service's reconcile loop and the container service's sync poller, which could permanently freeze a pod's deployment processing mid-reload, is fixed. The retired generation's classloaders are now closed after a configurable grace period (<code>dev.getelements.elements.runtime.unload.grace.period.seconds</code>, default 30 seconds) so in-flight requests finish first. Element authors should stop background executors through the new <code>ElementExecutors</code> facility or an Element close hook; see <a href="element-lifecycle-and-background-executors">Element Lifecycle and Background Executors</a>.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3,"anchor":"h-health-check-sees-enabled-but-not-running-deployments"} -->
<h3 id="h-health-check-sees-enabled-but-not-running-deployments" class="wp-block-heading">Health Check Sees Enabled-but-Not-Running Deployments</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>The health check only inspected a node's active runtimes, so an enabled, mission-critical deployment with <em>no</em> runtime at all (a reconcile frozen mid-reload, or a load stuck in retry backoff) reported a perfectly healthy instance while its Element routes were dead, and the pod stayed in the load balancer's rotation. The health check now also reports enabled, mission-critical deployments missing from the node's active runtimes beyond a configurable window (<code>dev.getelements.elements.health.deployment.absence.threshold.seconds</code>, default 600 seconds, chosen to cover a normal hot reload's record-free load window).</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3,"anchor":"h-unixfs-persistence-modules-run-on-macos"} -->
<h3 id="h-unixfs-persistence-modules-run-on-macos" class="wp-block-heading">UnixFS Persistence Modules Build and Test on macOS</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>The UnixFS transactional persistence layer assumed <code>SecureDirectoryStream</code> support in the JDK's directory streams, which Linux supplies but macOS never does; the modules' test suites could not run on a Mac at all. The garbage-collection, delete, and prune paths now fall back to plain recursive operations where the filesystem does not offer a secure stream. Linux behavior is unchanged.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p></p>
<!-- /wp:paragraph -->
