<h1>Cluster Fabric</h1>

<!-- wp:paragraph -->
<p>The cluster fabric lets multiple Elements instances form one logical server. Instances discover each other, dial each other over authenticated WebSocket connections, and route remotely-invokable element calls to whichever instance hosts the target element. This page covers what an operator needs to run a cluster: launch modes, discovery, credentials, and capacity thresholds.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"anchor":"h-launch-modes"} -->
<h2 id="h-launch-modes" class="wp-block-heading">Launch Modes</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Elements starts in one of two cluster modes, selected with the <code>--mode</code> flag on the main entry point (<code>jetty-ws</code>'s <code>ElementsMain</code>):</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><code>--mode external</code> (the default): the instance dials peers and can route calls to them, but does not serve the cluster endpoint and does not host deployments itself. This is today's behavior plus a cluster client.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><code>--mode worker</code>: everything <code>external</code> does, plus the instance serves the cluster endpoint and hosts element deployments.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:heading {"anchor":"h-endpoint"} -->
<h2 id="h-endpoint" class="wp-block-heading">The Cluster Endpoint</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Worker nodes serve the fabric at <code>ws[s]://&lt;host&gt;:&lt;port&gt;/cluster/v1</code>. The upgrade handshake is mandatory: a connection without valid credentials is rejected with HTTP 401 before the socket is accepted. There is no anonymous path into the fabric.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"anchor":"h-credentials"} -->
<h2 id="h-credentials" class="wp-block-heading">Handshake Credentials</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Two credential kinds are accepted on the handshake, and a dialing node presents whichever it is configured with. Both are validated before the socket is accepted.</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Minted session</strong> (the control-plane and system path): a standard Elements session, sent as the <code>Elements-SessionSecret</code> header and validated through the standard session machinery against the shared MongoDB.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>OIDC machine token</strong> (the automation path): a <code>MachineToken</code> issued by the platform, sent as <code>Authorization: Bearer &lt;token&gt;</code> and validated for signature, expiry, issuer, audience, and revocation.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:heading {"anchor":"h-discovery"} -->
<h2 id="h-discovery" class="wp-block-heading">Discovery</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>A node learns which peers exist through one of two discovery services:</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>DNS SRV</strong> (the default): the node polls an SRV record on an interval and connects to the workers it discovers. The SRV lookup emits <code>ws://</code>/<code>wss://</code> addresses pointing at each worker's cluster endpoint.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Static list</strong>: a fixed comma-separated list of peer addresses, useful for tests and small fixed deployments.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:heading {"anchor":"h-capacity-states"} -->
<h2 id="h-capacity-states" class="wp-block-heading">Capacity States and Routing</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Each worker reports its own capacity as instance metadata, pushed to connected peers on attach and on every change. The metadata carries the instance's quality (its load average divided by its core count), its heap utilization, its capacity state, and the deployments it hosts. Routing sends each call to the best connected peer that hosts the target deployment, gating on capacity:</p>
<!-- /wp:paragraph -->

<!-- wp:table -->
<figure class="wp-block-table"><table class="has-fixed-layout"><thead><tr><th>Condition</th><th>State</th><th>Effect on routing</th></tr></thead><tbody><tr><td>quality below 0.75 and heap below 85%</td><td><code>ACCEPTING</code></td><td>Normal routing target.</td></tr><tr><td>quality at or above 0.75, or heap at or above 85%</td><td><code>NEAR_CAPACITY</code></td><td>Still routed to, but ordered after <code>ACCEPTING</code> peers.</td></tr><tr><td>quality at or above 0.90, or heap at or above 95%</td><td><code>NOT_ACCEPTING_JOBS</code></td><td>Not routed to. Existing connections stay open.</td></tr></tbody></table></figure>
<!-- /wp:table -->

<!-- wp:heading {"anchor":"h-configuration-reference"} -->
<h2 id="h-configuration-reference" class="wp-block-heading">Configuration Reference</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>All keys are prefixed with <code>dev.getelements.elements.cluster.</code>. Defaults are shown.</p>
<!-- /wp:paragraph -->

<!-- wp:table -->
<figure class="wp-block-table"><table class="has-fixed-layout"><thead><tr><th>Key</th><th>Meaning</th><th>Default</th></tr></thead><tbody><tr><td><code>cluster.discovery.type</code></td><td>Which discovery service to run: <code>jndi</code> (DNS SRV) or <code>static</code>.</td><td><code>jndi</code></td></tr><tr><td><code>cluster.discovery.static.hosts</code></td><td>Comma-separated <code>ws[s]://</code> peer addresses, used when discovery is <code>static</code>.</td><td>empty</td></tr><tr><td><code>cluster.srv.query</code></td><td>The DNS SRV query template.</td><td><code>_elements._tcp.internal</code></td></tr><tr><td><code>cluster.srv.servers</code></td><td>Comma-separated DNS servers to consult, bypassing the system resolver.</td><td>empty (system resolver)</td></tr><tr><td><code>cluster.srv.authoritative</code></td><td>Whether the SRV feed is treated as authoritative.</td><td><code>true</code></td></tr><tr><td><code>cluster.auth.session.secret</code></td><td>The minted session presented on every peer dial.</td><td>empty</td></tr><tr><td><code>cluster.auth.machine.token</code></td><td>The OIDC machine token presented on every peer dial.</td><td>empty</td></tr><tr><td><code>cluster.auth.machine-token.audience</code></td><td>The audience a presented machine token must carry.</td><td><code>elements-cluster</code></td></tr><tr><td><code>cluster.metadata.near.capacity.quality</code></td><td>Quality at or above which the instance reports <code>NEAR_CAPACITY</code>.</td><td><code>0.75</code></td></tr><tr><td><code>cluster.metadata.not.accepting.quality</code></td><td>Quality at or above which the instance reports <code>NOT_ACCEPTING_JOBS</code>.</td><td><code>0.90</code></td></tr><tr><td><code>cluster.metadata.near.capacity.memory.percent</code></td><td>Heap use (percent) at or above which the instance reports <code>NEAR_CAPACITY</code>.</td><td><code>85.0</code></td></tr><tr><td><code>cluster.metadata.not.accepting.memory.percent</code></td><td>Heap use (percent) at or above which the instance reports <code>NOT_ACCEPTING_JOBS</code>.</td><td><code>95.0</code></td></tr></tbody></table></figure>
<!-- /wp:table -->

<!-- wp:heading {"anchor":"h-migration"} -->
<h2 id="h-migration" class="wp-block-heading">Migration from the Retired Real-Time System</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>The fabric replaces the retired JeroMQ-based real-time (<code>rt-*</code>) subsystem outright; there is no coexistence flag. If any deployment configuration still carries the old spellings, update them to the new keys:</p>
<!-- /wp:paragraph -->

<!-- wp:table -->
<figure class="wp-block-table"><table class="has-fixed-layout"><thead><tr><th>Retired key</th><th>Replacement</th></tr></thead><tbody><tr><td><code>dev.getelements.elements.rt.srv.authoritative</code></td><td><code>dev.getelements.elements.cluster.srv.authoritative</code></td></tr><tr><td><code>dev.getelements.elements.rt.transact.unix.fs.root</code></td><td><code>dev.getelements.elements.cluster.transact.unix.fs.root</code></td></tr><tr><td><code>dev.getelements.elements.rt.transact.journal.buffer.size</code></td><td><code>dev.getelements.elements.cluster.transact.journal.buffer.size</code></td></tr><tr><td><code>dev.getelements.elements.rt.git.element.storage.directory</code></td><td><code>dev.getelements.elements.git.element.storage.directory</code></td></tr></tbody></table></figure>
<!-- /wp:table -->

<!-- wp:heading {"anchor":"h-health"} -->
<h2 id="h-health" class="wp-block-heading">Health Checking</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Superuser callers of the health endpoint (the <code>/health</code> REST resource) receive the cluster node status: every node in the local registry snapshot, with each peer's connect address, state, and load, plus any known-but-not-ready instances surfaced as degraded.</p>
<!-- /wp:paragraph -->
