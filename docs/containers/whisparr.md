---
hide:
  - toc
title: hotio/whisparr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/whisparr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/whisparr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project v2](https://github.com/whisparr/whisparr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-link-16: Upstream Project v3](https://github.com/whisparr/whisparr-eros){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag22263" onclick="CopyToClipboard('tag22263');return false;" class="tag-decoration">v2</div><div id="tag26115" onclick="CopyToClipboard('tag26115');return false;" class="tag-decoration">v2-4e473c7</div><div id="tag15040" onclick="CopyToClipboard('tag15040');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag9613" onclick="CopyToClipboard('tag9613');return false;" class="tag-decoration">v2-v2</div><div id="tag17012" onclick="CopyToClipboard('tag17012');return false;" class="tag-decoration">v2-v2.3</div><div id="tag22938" onclick="CopyToClipboard('tag22938');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/4e473c717e9efdb71bcfc196c4d55b973a19f04d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47045260637" target="_blank">2026-12-03 05:48:18</a></td></tr>
<tr><td><div id="tag16949" onclick="CopyToClipboard('tag16949');return false;" class="tag-decoration">v2-develop</div><div id="tag29861" onclick="CopyToClipboard('tag29861');return false;" class="tag-decoration">v2-develop-93211c2</div><div id="tag27538" onclick="CopyToClipboard('tag27538');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag23282" onclick="CopyToClipboard('tag23282');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag27489" onclick="CopyToClipboard('tag27489');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag27617" onclick="CopyToClipboard('tag27617');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/93211c2c19c3653c9ed74cd7afa41ce6bd9626b8" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47281773356" target="_blank">2026-12-04 06:29:54</a></td></tr>
<tr><td><div id="tag11258" onclick="CopyToClipboard('tag11258');return false;" class="tag-decoration">v3</div><div id="tag31981" onclick="CopyToClipboard('tag31981');return false;" class="tag-decoration">v3-3c6cfd8</div><div id="tag2300" onclick="CopyToClipboard('tag2300');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag30283" onclick="CopyToClipboard('tag30283');return false;" class="tag-decoration">v3-v3</div><div id="tag3352" onclick="CopyToClipboard('tag3352');return false;" class="tag-decoration">v3-v3.6</div><div id="tag32666" onclick="CopyToClipboard('tag32666');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/3c6cfd82238c1b9315fbd2fcb6223892c482d2c8" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47045245685" target="_blank">2026-12-03 05:48:10</a></td></tr>
<tr><td><div id="tag2632" onclick="CopyToClipboard('tag2632');return false;" class="tag-decoration">v3-develop</div><div id="tag29176" onclick="CopyToClipboard('tag29176');return false;" class="tag-decoration">v3-develop-f0db9e3</div><div id="tag16111" onclick="CopyToClipboard('tag16111');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag11061" onclick="CopyToClipboard('tag11061');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag13184" onclick="CopyToClipboard('tag13184');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag31023" onclick="CopyToClipboard('tag31023');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/f0db9e3fc23dd87113acad9890b0c4b3210aee03" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47045250469" target="_blank">2026-12-03 05:48:13</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="whisparr" \
        -p 6969:6969 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="6969/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/whisparr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      whisparr:
        container_name: whisparr
        image: ghcr.io/hotio/whisparr
        ports:
          - "6969:6969"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=6969/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
