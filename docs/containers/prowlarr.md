---
hide:
  - toc
title: hotio/prowlarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/prowlarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/prowlarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/prowlarr/prowlarr){ class="header-links" target="_blank" rel="noopener" }  

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div id="tag5272" onclick="CopyToClipboard('tag5272');return false;" class="tag-decoration">nightly</div><div id="tag27821" onclick="CopyToClipboard('tag27821');return false;" class="tag-decoration">nightly-f135008</div><div id="tag18176" onclick="CopyToClipboard('tag18176');return false;" class="tag-decoration">nightly-3.2.1.5852</div></td><td>nightly</td><td><a href="https://github.com/hotio/prowlarr/commit/f13500885c0b6ee83defbd241150bdb78a96f850" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/48425182368" target="_blank">2026-12-09 22:54:48</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag11028" onclick="CopyToClipboard('tag11028');return false;" class="tag-decoration">release</div><div id="tag32276" onclick="CopyToClipboard('tag32276');return false;" class="tag-decoration">release-114eab3</div><div id="tag8889" onclick="CopyToClipboard('tag8889');return false;" class="tag-decoration">release-3.1.0.5799</div></td><td>master</td><td><a href="https://github.com/hotio/prowlarr/commit/114eab3425fc3685408739e06c384aeabef14a50" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/48880422854" target="_blank">2026-12-11 21:33:31</a></td></tr>
<tr><td><div id="tag18575" onclick="CopyToClipboard('tag18575');return false;" class="tag-decoration">testing</div><div id="tag21837" onclick="CopyToClipboard('tag21837');return false;" class="tag-decoration">testing-59baa55</div><div id="tag13819" onclick="CopyToClipboard('tag13819');return false;" class="tag-decoration">testing-3.2.0.5840</div></td><td>develop</td><td><a href="https://github.com/hotio/prowlarr/commit/59baa55384b6f6a8b49480908354c2ae069c3158" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/48880423273" target="_blank">2026-12-11 21:33:31</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="prowlarr" \
        -p 9696:9696 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9696/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/prowlarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      prowlarr:
        container_name: prowlarr
        image: ghcr.io/hotio/prowlarr
        ports:
          - "9696:9696"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9696/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
