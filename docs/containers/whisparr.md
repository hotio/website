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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag31904" onclick="CopyToClipboard('tag31904');return false;" class="tag-decoration">v2</div><div id="tag26186" onclick="CopyToClipboard('tag26186');return false;" class="tag-decoration">v2-4e473c7</div><div id="tag10751" onclick="CopyToClipboard('tag10751');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag13156" onclick="CopyToClipboard('tag13156');return false;" class="tag-decoration">v2-v2</div><div id="tag5495" onclick="CopyToClipboard('tag5495');return false;" class="tag-decoration">v2-v2.3</div><div id="tag32691" onclick="CopyToClipboard('tag32691');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/4e473c717e9efdb71bcfc196c4d55b973a19f04d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47045260637" target="_blank">2026-12-03 05:48:18</a></td></tr>
<tr><td><div id="tag23949" onclick="CopyToClipboard('tag23949');return false;" class="tag-decoration">v2-develop</div><div id="tag9696" onclick="CopyToClipboard('tag9696');return false;" class="tag-decoration">v2-develop-f1bbcc8</div><div id="tag9599" onclick="CopyToClipboard('tag9599');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag10985" onclick="CopyToClipboard('tag10985');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag19834" onclick="CopyToClipboard('tag19834');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag17980" onclick="CopyToClipboard('tag17980');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/f1bbcc850f85b943dacdd0fa039bd5dc7e334b1c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/46814774858" target="_blank">2026-12-02 05:07:21</a></td></tr>
<tr><td><div id="tag30856" onclick="CopyToClipboard('tag30856');return false;" class="tag-decoration">v3</div><div id="tag27669" onclick="CopyToClipboard('tag27669');return false;" class="tag-decoration">v3-3c6cfd8</div><div id="tag29347" onclick="CopyToClipboard('tag29347');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag12679" onclick="CopyToClipboard('tag12679');return false;" class="tag-decoration">v3-v3</div><div id="tag32677" onclick="CopyToClipboard('tag32677');return false;" class="tag-decoration">v3-v3.6</div><div id="tag208" onclick="CopyToClipboard('tag208');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/3c6cfd82238c1b9315fbd2fcb6223892c482d2c8" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47045245685" target="_blank">2026-12-03 05:48:10</a></td></tr>
<tr><td><div id="tag14449" onclick="CopyToClipboard('tag14449');return false;" class="tag-decoration">v3-develop</div><div id="tag4719" onclick="CopyToClipboard('tag4719');return false;" class="tag-decoration">v3-develop-f0db9e3</div><div id="tag32419" onclick="CopyToClipboard('tag32419');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag7955" onclick="CopyToClipboard('tag7955');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag15632" onclick="CopyToClipboard('tag15632');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag19430" onclick="CopyToClipboard('tag19430');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/f0db9e3fc23dd87113acad9890b0c4b3210aee03" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47045250469" target="_blank">2026-12-03 05:48:13</a></td></tr>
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
