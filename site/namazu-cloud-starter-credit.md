<h1>Namazu Cloud Starter Credit</h1>

<!-- wp:paragraph -->
<p>A Namazu Cloud deployment can welcome new accounts with a starter credit: a fixed amount of free usage applied automatically while your account has no metered activity yet. The portal surfaces it as a card on the dashboard's overview page, so a new account sees its free credit before the first instance is created. Whether the card appears at all, and what amount it shows, is decided by the deployment's configuration, not by the portal itself.</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity"/>
<!-- /wp:separator -->

<!-- wp:heading {"anchor":"h-what-you-see-as-a-user"} -->
<h2 id="h-what-you-see-as-a-user" class="wp-block-heading">What You See as a User</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>When your deployment arms the starter credit, the dashboard's overview page shows an amber card reading <strong>Welcome - your account includes starter credit</strong>, with the amount (for example, <strong>$25</strong>) highlighted. Underneath, one line says where the credit applies and that it applies automatically; the usage readout on the same page shows it at work.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The card is shown only while the account has no metered usage yet. Once your account starts metering usage, the card goes away and the normal usage readout takes over. The amount is a display string the deployment sets, so it reads exactly how the deployment intends it (with a currency symbol or without).</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>If the card does not appear, the deployment has not configured a starter credit. That is a configuration state, not an error: an unconfigured deployment hides the card entirely. There is no dollar figure built into Namazu Cloud, so nothing is implied about credit you do not see.</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity"/>
<!-- /wp:separator -->

<!-- wp:heading {"anchor":"h-how-it-is-configured"} -->
<h2 id="h-how-it-is-configured" class="wp-block-heading">How It Is Configured</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>The starter credit is deployment-configured through two standard Elements deployment attributes on the Namazu Cloud Element. Both default to blank, and both blanks mean the same thing: the portal hides the starter credit card.</p>
<!-- /wp:paragraph -->

<!-- wp:table -->
<figure class="wp-block-table"><table class="has-fixed-layout"><thead><tr><th>Attribute</th><th>Default</th><th>Description</th></tr></thead><tbody><tr><td><code>com.namazustudios.cloud.starter-credit.amount</code></td><td><em>blank</em></td><td>The display amount, rendered verbatim on the card (for example <code>$25</code>). Blank hides the card entirely. No code change is needed when the amount is decided; set the attribute and the card appears on the next dashboard load.</td></tr><tr><td><code>com.namazustudios.cloud.starter-credit.note</code></td><td><em>blank</em></td><td>Where the credit applies (for example, <code>applies automatically to your metered usage</code>). Optional; blank omits the line from the card.</td></tr></tbody></table></figure>
<!-- /wp:table -->

<!-- wp:paragraph -->
<p>Set attributes the same way as any other Element attribute: from the superuser admin panel under Element Management (edit the deployment's attributes, no redeploy needed), or baked into the Element's <code>dev.getelements.element.attributes.properties</code> when building the archive. See <a href="configuring-the-stripe-element">Configuring the Stripe Element</a> for the general attribute-setting workflow, which applies here too.</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity"/>
<!-- /wp:separator -->

<!-- wp:heading {"anchor":"h-the-config-endpoint"} -->
<h2 id="h-the-config-endpoint" class="wp-block-heading">The /config Endpoint</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>The portal reads the starter credit from the Element's client-facing configuration endpoint, <code>GET /config</code>, which it fetches once per dashboard load. Once the amount attribute is set, the response carries a <code>starterCredit</code> block:</p>
<!-- /wp:paragraph -->

<!-- wp:code -->
<pre class="wp-block-code"><code>{
  "starterCredit": {
    "amount": "$25",
    "note": "applies automatically to your metered usage"
  }
}</code></pre>
<!-- /wp:code -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><code>amount</code> is the attribute's string, rendered verbatim on the card.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><code>note</code> is <code>null</code> when the note attribute is blank.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>The whole <code>starterCredit</code> block is <code>null</code> when the amount attribute is blank (the default), and the portal hides the card.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity"/>
<!-- /wp:separator -->

<!-- wp:heading {"anchor":"h-your-display-name"} -->
<h2 id="h-your-display-name" class="wp-block-heading">Your Display Name</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>The name you pick at sign-up is authoritative. When your account's profile is created, whether at sign-up or later by the portal's backfill or by the Element's automatic profile creation, the display name is the user name you signed up with, never a generated one. The generated identity that Elements creates alongside a profile only seeds the avatar image; it never replaces the name you picked. See <a href="namazu-cloud-account">Namazu Cloud Account</a>.</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity"/>
<!-- /wp:separator -->

<!-- wp:heading {"anchor":"h-related-pages"} -->
<h2 id="h-related-pages" class="wp-block-heading">Related Pages</h2>
<!-- /wp:heading -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><a href="namazu-cloud-account">Namazu Cloud Account</a>. Signing up and what your display name is</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><a href="namazu-cloud-billing">Namazu Cloud Billing</a>. Setting up the payment method your organization needs</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><a href="configuring-the-stripe-element">Configuring the Stripe Element</a>. The deployment-attribute workflow used to arm the starter credit</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->
