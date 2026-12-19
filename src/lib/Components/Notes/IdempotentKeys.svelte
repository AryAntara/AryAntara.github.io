<div class="note-body mt-3 text-sm leading-relaxed text-muted">
	<p class="max-w-prose">
		A client retries a request. The first attempt already committed. Without protection, the write
		runs twice — two charges, two emails, two jobs. An idempotency key is the smallest mechanism
		that makes retries safe.
	</p>

	<div class="mt-10 space-y-10">
		<section>
			<h3 class="text-sm font-medium text-paper">The key</h3>
			<p class="mt-2 max-w-prose">
				The client generates one unique value per <em>logical operation</em> — a UUIDv7 or ULID is fine
				— and sends it with the request. Retries of that same operation reuse the key. A new operation
				always gets a new key.
			</p>
			<pre class="mt-4 overflow-x-auto border border-line bg-ink p-4 text-xs text-paper"><code
					>POST /payments
Idempotency-Key: 0192f0c4-7d3a-7c2e-9b1a-6c1f0e2a8d55
Content-Type: application/json

&#123; "amount": 25000, "currency": "IDR" &#125;</code
				></pre>
		</section>

		<section>
			<h3 class="text-sm font-medium text-paper">The flow</h3>
			<ol class="mt-2 max-w-prose list-decimal space-y-1.5 pl-5">
				<li>Receive the request and read the key.</li>
				<li>Atomically insert the key with status <code>in_progress</code>.</li>
				<li>If the insert wins, run the handler, store the response, mark it completed.</li>
				<li>If the key already exists and is completed, return the stored response.</li>
				<li>
					If it exists and is still in progress, return <code>409</code> and let the client retry later.
				</li>
				<li>
					If it exists but the body hash differs, return <code>422</code> — the key was reused incorrectly.
				</li>
			</ol>
		</section>

		<section>
			<h3 class="text-sm font-medium text-paper">Storage</h3>
			<p class="mt-2 max-w-prose">
				One row per key. The primary key should be scoped by account, so two users can never
				collide.
			</p>
			<pre class="mt-4 overflow-x-auto border border-line bg-ink p-4 text-xs text-paper"><code
					>create table idempotency_keys (
  user_id      text        not null,
  key          text        not null,
  endpoint     text        not null,
  request_hash text        not null,
  status       text        not null default 'in_progress',
  status_code  int,
  response     jsonb,
  created_at   timestamptz not null default now(),
  expires_at   timestamptz not null,
  primary key (user_id, key)
);</code
				></pre>
			<p class="mt-3 max-w-prose">
				Redis works too, as long as the insert is atomic (<code>SET NX</code>) and the TTL matches
				your retry window. Postgres is simpler when you already need the audit trail.
			</p>
		</section>

		<section>
			<h3 class="text-sm font-medium text-paper">Rules of thumb</h3>
			<ul class="mt-2 max-w-prose list-disc space-y-1.5 pl-5">
				<li>
					Hash the request body and store it. Same key, different payload is a bug, not a retry.
				</li>
				<li>Store the full response — status code and body — so replays are faithful.</li>
				<li>Never check-then-insert. Let the unique constraint decide the winner.</li>
				<li>Pick a TTL on purpose: 24 hours is common; it must outlive your longest retry.</li>
				<li>Expire rows with a job. An idempotency table with no cleanup is a slow leak.</li>
			</ul>
		</section>

		<section>
			<h3 class="text-sm font-medium text-paper">When you don’t need one</h3>
			<p class="mt-2 max-w-prose">
				Pure reads are already idempotent. So are most <code>PUT</code> and <code>DELETE</code>
				calls when the semantics are truly “set this state”. You need a key for anything with a side
				effect that must happen exactly once: <code>POST</code> payments, sending mail, enqueueing jobs.
			</p>
		</section>
	</div>
</div>
