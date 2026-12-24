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
<tr><td><div id="tag30850" onclick="CopyToClipboard('tag30850');return false;" class="tag-decoration">nightly</div><div id="tag30943" onclick="CopyToClipboard('tag30943');return false;" class="tag-decoration">nightly-fe7edd4</div><div id="tag27941" onclick="CopyToClipboard('tag27941');return false;" class="tag-decoration">nightly-3.3.0.5896</div></td><td>nightly</td><td><a href="https://github.com/hotio/prowlarr/commit/fe7edd48a75dbdec43f239f44ca6918c2f9d0a6a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/51666878512" target="_blank">2026-12-24 21:05:26</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag26605" onclick="CopyToClipboard('tag26605');return false;" class="tag-decoration">release</div><div id="tag14200" onclick="CopyToClipboard('tag14200');return false;" class="tag-decoration">release-10d4522</div><div id="tag15433" onclick="CopyToClipboard('tag15433');return false;" class="tag-decoration">release-3.2.1.5871</div></td><td>master</td><td><a href="https://github.com/hotio/prowlarr/commit/10d452208a49feb035744185a208b77f1bc72e6e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/51371031256" target="_blank">2026-12-23 15:37:40</a></td></tr>
<tr><td><div id="tag965" onclick="CopyToClipboard('tag965');return false;" class="tag-decoration">testing</div><div id="tag14918" onclick="CopyToClipboard('tag14918');return false;" class="tag-decoration">testing-335bd4e</div><div id="tag14470" onclick="CopyToClipboard('tag14470');return false;" class="tag-decoration">testing-3.2.1.5871</div></td><td>develop</td><td><a href="https://github.com/hotio/prowlarr/commit/335bd4e58d846a4554eac824efc0121688d413fa" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/51371041165" target="_blank">2026-12-23 15:37:42</a></td></tr>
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
