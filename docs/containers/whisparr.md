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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag16200" onclick="CopyToClipboard('tag16200');return false;" class="tag-decoration">v2</div><div id="tag29386" onclick="CopyToClipboard('tag29386');return false;" class="tag-decoration">v2-63dfe5b</div><div id="tag17217" onclick="CopyToClipboard('tag17217');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag8369" onclick="CopyToClipboard('tag8369');return false;" class="tag-decoration">v2-v2</div><div id="tag9899" onclick="CopyToClipboard('tag9899');return false;" class="tag-decoration">v2-v2.3</div><div id="tag19157" onclick="CopyToClipboard('tag19157');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/63dfe5b72f4b02baa594a19aee784a3083405fac" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/46814775551" target="_blank">2026-12-02 05:07:22</a></td></tr>
<tr><td><div id="tag24108" onclick="CopyToClipboard('tag24108');return false;" class="tag-decoration">v2-develop</div><div id="tag20764" onclick="CopyToClipboard('tag20764');return false;" class="tag-decoration">v2-develop-f1bbcc8</div><div id="tag8896" onclick="CopyToClipboard('tag8896');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag26105" onclick="CopyToClipboard('tag26105');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag31434" onclick="CopyToClipboard('tag31434');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag9815" onclick="CopyToClipboard('tag9815');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/f1bbcc850f85b943dacdd0fa039bd5dc7e334b1c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/46814774858" target="_blank">2026-12-02 05:07:21</a></td></tr>
<tr><td><div id="tag23922" onclick="CopyToClipboard('tag23922');return false;" class="tag-decoration">v3</div><div id="tag1977" onclick="CopyToClipboard('tag1977');return false;" class="tag-decoration">v3-3c6cfd8</div><div id="tag28692" onclick="CopyToClipboard('tag28692');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag30861" onclick="CopyToClipboard('tag30861');return false;" class="tag-decoration">v3-v3</div><div id="tag2897" onclick="CopyToClipboard('tag2897');return false;" class="tag-decoration">v3-v3.6</div><div id="tag29572" onclick="CopyToClipboard('tag29572');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/3c6cfd82238c1b9315fbd2fcb6223892c482d2c8" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47045245685" target="_blank">2026-12-03 05:48:10</a></td></tr>
<tr><td><div id="tag5933" onclick="CopyToClipboard('tag5933');return false;" class="tag-decoration">v3-develop</div><div id="tag26555" onclick="CopyToClipboard('tag26555');return false;" class="tag-decoration">v3-develop-c6cd009</div><div id="tag26622" onclick="CopyToClipboard('tag26622');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag27593" onclick="CopyToClipboard('tag27593');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag19595" onclick="CopyToClipboard('tag19595');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag16954" onclick="CopyToClipboard('tag16954');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/c6cd0090edc6a8e9ae4f1773039bc7acb15606fa" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/46814774182" target="_blank">2026-12-02 05:07:21</a></td></tr>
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
