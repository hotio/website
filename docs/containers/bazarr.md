---
hide:
  - toc
title: hotio/bazarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/bazarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/bazarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/morpheus65535/bazarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag25858" onclick="CopyToClipboard('tag25858');return false;" class="tag-decoration">nightly</div><div id="tag14621" onclick="CopyToClipboard('tag14621');return false;" class="tag-decoration">nightly-f8ce392</div><div id="tag31583" onclick="CopyToClipboard('tag31583');return false;" class="tag-decoration">nightly-1.6.4-beta.12</div><div id="tag17717" onclick="CopyToClipboard('tag17717');return false;" class="tag-decoration">nightly-v1</div><div id="tag3205" onclick="CopyToClipboard('tag3205');return false;" class="tag-decoration">nightly-v1.6</div><div id="tag16151" onclick="CopyToClipboard('tag16151');return false;" class="tag-decoration">nightly-v1.6.4</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/bazarr/commit/f8ce392c1c0fcd9752d305cd4c9a32dc66f40cf2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/51948784322" target="_blank">2026-12-26 12:37:36</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag14166" onclick="CopyToClipboard('tag14166');return false;" class="tag-decoration">release</div><div id="tag7905" onclick="CopyToClipboard('tag7905');return false;" class="tag-decoration">release-d1ebe0f</div><div id="tag10282" onclick="CopyToClipboard('tag10282');return false;" class="tag-decoration">release-1.6.3</div><div id="tag25765" onclick="CopyToClipboard('tag25765');return false;" class="tag-decoration">release-v1</div><div id="tag17813" onclick="CopyToClipboard('tag17813');return false;" class="tag-decoration">release-v1.6</div><div id="tag22098" onclick="CopyToClipboard('tag22098');return false;" class="tag-decoration">release-v1.6.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/bazarr/commit/d1ebe0f3b3f654ab874db108511127f245d75e25" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/51900090878" target="_blank">2026-12-26 05:00:35</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="bazarr" \
        -p 6767:6767 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="6767/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/bazarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      bazarr:
        container_name: bazarr
        image: ghcr.io/hotio/bazarr
        ports:
          - "6767:6767"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=6767/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
