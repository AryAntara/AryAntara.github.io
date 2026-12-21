<div class="note-body mt-3 text-sm leading-relaxed text-muted">
	<p class="max-w-prose">
		Server-Sent Events look like the cheapest realtime feature you can ship: one request, plain
		text, automatic reconnect. On native PHP the illusion lasts until the second user opens the
		page.
	</p>

	<div class="mt-10 space-y-10">
		<section>
			<h3 class="text-sm font-medium text-paper">Every connection owns a worker</h3>
			<p class="mt-2 max-w-prose">
				PHP-FPM does not multiplex requests. An open SSE stream pins one <code>php-fpm</code> child
				for its entire lifetime. With <code>pm.max_children = 10</code>, the eleventh visitor — any
				visitor, on any page — queues until that child exits. A few dashboard tabs left open are
				enough to take the whole site down.
			</p>
			<p class="mt-2 max-w-prose">
				Sessions make it worse. If the handler calls <code>session_start()</code> and never releases it,
				PHP holds the session file lock while streaming, and every other request from the same user blocks
				behind it.
			</p>
		</section>

		<section>
			<h3 class="text-sm font-medium text-paper">Buffering, in three places</h3>
			<p class="mt-2 max-w-prose">
				Events arrive in bursts — or at the end — because three layers buffer independently: PHP's
				output buffer (and <code>zlib.output_compression</code>), the web server's FastCGI buffer,
				and any gzip or proxy in front. You have to switch all of them off.
			</p>
			<pre class="mt-4 overflow-x-auto border border-line bg-ink p-4 text-xs text-paper"><code
					>&lt;?php
session_write_close();
set_time_limit(0);
ignore_user_abort(true);

while (ob_get_level() &gt; 0) &#123;
    ob_end_clean();
&#125;

header('Content-Type: text/event-stream');
header('Cache-Control: no-cache');
header('X-Accel-Buffering: no'); // nginx: don't buffer this response</code
				></pre>
			<pre class="mt-3 overflow-x-auto border border-line bg-ink p-4 text-xs text-paper"><code
					>location /events &#123;
    fastcgi_buffering off;
    gzip off;
    fastcgi_read_timeout 1h;
    fastcgi_pass php-fpm;
&#125;</code
				></pre>
			<p class="mt-3 max-w-prose">
				Miss one of these and the client receives nothing while your code insists it already
				flushed. Chrome's EventSource also gives up if the first bytes take too long.
			</p>
		</section>

		<section>
			<h3 class="text-sm font-medium text-paper">Timeouts you cannot outrun</h3>
			<p class="mt-2 max-w-prose">
				Defaults are built for short requests: nginx <code>fastcgi_read_timeout</code> is 60
				seconds, PHP-FPM has <code>request_terminate_timeout</code>, and
				<code>max_execution_time</code>
				caps the script. You can raise all three on a server you control. On shared hosting you usually
				cannot, and the stream dies silently while the browser reconnects forever.
			</p>
		</section>

		<section>
			<h3 class="text-sm font-medium text-paper">You cannot reliably detect disconnects</h3>
			<p class="mt-2 max-w-prose">
				<code>connection_aborted()</code> only updates after PHP tries to write. A
				<code>sleep(30)</code> loop keeps a worker hostage for 30 seconds after the tab closed. That is
				why every SSE loop needs a short heartbeat: the write is both liveness and the only disconnect
				check you get.
			</p>
			<pre class="mt-4 overflow-x-auto border border-line bg-ink p-4 text-xs text-paper"><code
					>echo "retry: 3000\n\n";

while (!connection_aborted()) &#123;
    $payload = json_encode(['time' =&gt; time()]);

    echo "event: tick\n";
    echo "data: &#123;$payload&#125;\n\n";
    flush(); // push it past PHP's buffer

    sleep(5); // heartbeat = disconnect check
&#125;</code
				></pre>
			<p class="mt-3 max-w-prose">
				Even this is a demo, not infrastructure: one process per client, no backpressure, no
				fan-out. For each event you still need a queue or Redis pub/sub shared between PHP workers.
			</p>
		</section>

		<section>
			<h3 class="text-sm font-medium text-paper">When it is still fine</h3>
			<ul class="mt-2 max-w-prose list-disc space-y-1.5 pl-5">
				<li>
					An internal tool with a handful of concurrent users, and a raised
					<code>pm.max_children</code> to prove it.
				</li>
				<li>
					Development only: <code>php -S</code> is single-threaded, so even one stream freezes the
					dev server unless <code>PHP_CLI_SERVER_WORKERS</code> is set.
				</li>
				<li>
					Behind an event-loop runtime — Swoole, RoadRunner, ReactPHP — where SSE is no longer
					“native PHP”.
				</li>
			</ul>
		</section>

		<section>
			<h3 class="text-sm font-medium text-paper">The honest architecture</h3>
			<p class="mt-2 max-w-prose">
				Treat PHP as a publisher, not a streamer. PHP writes events to Redis, a small Bun/Node/Go
				service holds the connections and fans out, or you use a ready-made hub such as Mercure. If
				the product can tolerate a five-second delay, polling is cheaper than all of this and keeps
				PHP inside its request/response contract.
			</p>
		</section>

		<section>
			<h3 class="text-sm font-medium text-paper">Checklist before shipping SSE on PHP</h3>
			<ul class="mt-2 max-w-prose list-disc space-y-1.5 pl-5">
				<li>
					Worker budget: peak streams &lt; available <code>pm.max_children</code>, with headroom.
				</li>
				<li><code>session_write_close()</code> before the loop.</li>
				<li>All output buffering and compression disabled, at every hop.</li>
				<li>
					Timeouts raised in nginx, FPM, and PHP — or a load balancer you do not control will cut
					the line.
				</li>
				<li>A heartbeat of 15–30 seconds so disconnects free the worker.</li>
				<li>Automatic reconnect tested by killing the stream mid-event.</li>
			</ul>
		</section>
	</div>
</div>
