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
<tr><td><div id="tag2350" onclick="CopyToClipboard('tag2350');return false;" class="tag-decoration">nightly</div><div id="tag17358" onclick="CopyToClipboard('tag17358');return false;" class="tag-decoration">nightly-1217907</div><div id="tag19377" onclick="CopyToClipboard('tag19377');return false;" class="tag-decoration">nightly-1.6.4-beta.3</div><div id="tag5499" onclick="CopyToClipboard('tag5499');return false;" class="tag-decoration">nightly-v1</div><div id="tag10107" onclick="CopyToClipboard('tag10107');return false;" class="tag-decoration">nightly-v1.6</div><div id="tag21544" onclick="CopyToClipboard('tag21544');return false;" class="tag-decoration">nightly-v1.6.4</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/bazarr/commit/1217907398e489a9554edfd636bf0fec273cf158" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/50225035388" target="_blank">2026-12-18 04:29:25</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag23593" onclick="CopyToClipboard('tag23593');return false;" class="tag-decoration">release</div><div id="tag11261" onclick="CopyToClipboard('tag11261');return false;" class="tag-decoration">release-1d4a486</div><div id="tag29747" onclick="CopyToClipboard('tag29747');return false;" class="tag-decoration">release-1.6.3</div><div id="tag28018" onclick="CopyToClipboard('tag28018');return false;" class="tag-decoration">release-v1</div><div id="tag11106" onclick="CopyToClipboard('tag11106');return false;" class="tag-decoration">release-v1.6</div><div id="tag19358" onclick="CopyToClipboard('tag19358');return false;" class="tag-decoration">release-v1.6.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/bazarr/commit/1d4a486250f2825542fc5b1bb814b9458d25f94b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/49944480230" target="_blank">2026-12-17 00:46:23</a></td></tr>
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
