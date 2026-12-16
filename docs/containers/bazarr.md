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
<tr><td><div id="tag30688" onclick="CopyToClipboard('tag30688');return false;" class="tag-decoration">nightly</div><div id="tag12301" onclick="CopyToClipboard('tag12301');return false;" class="tag-decoration">nightly-1c073f7</div><div id="tag976" onclick="CopyToClipboard('tag976');return false;" class="tag-decoration">nightly-1.6.4-beta.2</div><div id="tag31359" onclick="CopyToClipboard('tag31359');return false;" class="tag-decoration">nightly-v1</div><div id="tag878" onclick="CopyToClipboard('tag878');return false;" class="tag-decoration">nightly-v1.6</div><div id="tag30682" onclick="CopyToClipboard('tag30682');return false;" class="tag-decoration">nightly-v1.6.4</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/bazarr/commit/1c073f751f008d16dc9b9fb491d02aff23e658d8" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/49747900318" target="_blank">2026-12-16 07:53:31</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag1712" onclick="CopyToClipboard('tag1712');return false;" class="tag-decoration">release</div><div id="tag31538" onclick="CopyToClipboard('tag31538');return false;" class="tag-decoration">release-4a05992</div><div id="tag17300" onclick="CopyToClipboard('tag17300');return false;" class="tag-decoration">release-1.6.3</div><div id="tag9491" onclick="CopyToClipboard('tag9491');return false;" class="tag-decoration">release-v1</div><div id="tag15273" onclick="CopyToClipboard('tag15273');return false;" class="tag-decoration">release-v1.6</div><div id="tag23046" onclick="CopyToClipboard('tag23046');return false;" class="tag-decoration">release-v1.6.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/bazarr/commit/4a0599265cfc3bac3761ccc42ba5b135a1e0140d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/49403906187" target="_blank">2026-12-14 22:02:12</a></td></tr>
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
