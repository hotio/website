---
hide:
  - toc
title: hotio/tautulli
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/tautulli){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/tautulli){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/tautulli/tautulli){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag18744" onclick="CopyToClipboard('tag18744');return false;" class="tag-decoration">release</div><div id="tag24783" onclick="CopyToClipboard('tag24783');return false;" class="tag-decoration">release-1aecf49</div><div id="tag22764" onclick="CopyToClipboard('tag22764');return false;" class="tag-decoration">release-2.19.2</div><div id="tag21889" onclick="CopyToClipboard('tag21889');return false;" class="tag-decoration">release-v2</div><div id="tag32763" onclick="CopyToClipboard('tag32763');return false;" class="tag-decoration">release-v2.19</div><div id="tag21622" onclick="CopyToClipboard('tag21622');return false;" class="tag-decoration">release-v2.19.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/tautulli/commit/1aecf49ff5826fe5058f66c82dd82aa5f6720a9e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/48386651842" target="_blank">2026-12-09 19:30:11</a></td></tr>
<tr><td><div id="tag2626" onclick="CopyToClipboard('tag2626');return false;" class="tag-decoration">testing</div><div id="tag3460" onclick="CopyToClipboard('tag3460');return false;" class="tag-decoration">testing-b69579e</div><div id="tag27320" onclick="CopyToClipboard('tag27320');return false;" class="tag-decoration">testing-2.19.2</div><div id="tag26035" onclick="CopyToClipboard('tag26035');return false;" class="tag-decoration">testing-v2</div><div id="tag22297" onclick="CopyToClipboard('tag22297');return false;" class="tag-decoration">testing-v2.19</div><div id="tag31310" onclick="CopyToClipboard('tag31310');return false;" class="tag-decoration">testing-v2.19.2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/tautulli/commit/b69579e33ec1eeb8cb7bbbba5a823001d0c73192" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/48386665799" target="_blank">2026-12-09 19:30:15</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="tautulli" \
        -p 8181:8181 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="8181/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/tautulli
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      tautulli:
        container_name: tautulli
        image: ghcr.io/hotio/tautulli
        ports:
          - "8181:8181"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8181/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
