<div class="note-body mt-3 text-sm leading-relaxed text-muted">
	<p class="max-w-prose">
		Two questions get mixed up all the time: <em>what is this thing</em>, and
		<em>what does it look like right now</em>? A URI answers the first. A representation answers the
		second, and it can change without the identifier changing at all.
	</p>

	<div class="mt-10 space-y-10">
		<section>
			<h3 class="text-sm font-medium text-paper">Resource vs. representation</h3>
			<p class="mt-2 max-w-prose">
				A resource is a conceptual mapping — an order, a customer, a report — not the row in your
				database. It is identified by a URI and stays the same while its state moves.
			</p>
			<p class="mt-2 max-w-prose">
				A representation is the bytes you get back at one moment: JSON, HTML, CSV, plus metadata
				like
				<code>Content-Type</code>, <code>ETag</code>, and <code>Last-Modified</code>. One resource
				can have many representations; a representation belongs to one resource at one point in
				time.
			</p>
			<pre class="mt-4 overflow-x-auto border border-line bg-ink p-4 text-xs text-paper"><code
					>GET /orders/1042 HTTP/1.1
Accept: application/json

HTTP/1.1 200 OK
Content-Type: application/json
ETag: "8f14e45f"

&#123; "id": "1042", "status": "shipped" &#125;</code
				></pre>
		</section>

		<section>
			<h3 class="text-sm font-medium text-paper">Identifiers</h3>
			<ul class="mt-2 max-w-prose list-disc space-y-1.5 pl-5">
				<li>
					Name things, not actions: <code>/orders/1042</code>, not <code>/getOrder?id=1042</code>.
				</li>
				<li>Collections are plural and nest by ownership: <code>/orders/1042/items</code>.</li>
				<li>
					Identifiers are permanent. If one must move, answer with <code>301</code> or
					<code>308</code>.
				</li>
				<li>Prefer opaque ids (ULID, UUID) over auto-increment keys when enumeration is a risk.</li>
			</ul>
		</section>

		<section>
			<h3 class="text-sm font-medium text-paper">State lives on the server</h3>
			<p class="mt-2 max-w-prose">
				The server owns resource state. The client owns its own application state plus a copy of the
				last representation it saw. Requests should be self-contained: credentials and context
				travel with each one, never in “the previous request”.
			</p>
			<p class="mt-2 max-w-prose">
				That separation is what makes conditional requests work. <code>If-None-Match</code> with the
				last <code>ETag</code> returns <code>304</code> when nothing changed. <code>If-Match</code>
				returns <code>412</code> when someone else got there first — optimistic concurrency without locks.
			</p>
			<pre class="mt-4 overflow-x-auto border border-line bg-ink p-4 text-xs text-paper"><code
					>PUT /orders/1042 HTTP/1.1
If-Match: "8f14e45f"
Content-Type: application/json

&#123; "status": "cancelled" &#125;</code
				></pre>
		</section>

		<section>
			<h3 class="text-sm font-medium text-paper">Media types carry meaning</h3>
			<p class="mt-2 max-w-prose">
				<code>Content-Type</code> describes the bytes in the request or response;
				<code>Accept</code>
				negotiates what the client can read. Get the distinction wrong and you send
				<code>406 Not Acceptable</code> when you meant <code>415 Unsupported Media Type</code>. When
				a shape changes incompatibly, version the media type rather than leaking a version into
				every path.
			</p>
		</section>

		<section>
			<h3 class="text-sm font-medium text-paper">Checklist</h3>
			<ul class="mt-2 max-w-prose list-disc space-y-1.5 pl-5">
				<li>The URL names a thing; the response describes its state.</li>
				<li>Collection, item, and sub-resource shapes stay consistent.</li>
				<li>Mutable resources expose an <code>ETag</code> and support conditional requests.</li>
				<li>No verbs in paths, no database keys leaked, no per-client response shapes.</li>
			</ul>
		</section>
	</div>
</div>
