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
<tr><td><div id="tag31107" onclick="CopyToClipboard('tag31107');return false;" class="tag-decoration">nightly</div><div id="tag9917" onclick="CopyToClipboard('tag9917');return false;" class="tag-decoration">nightly-aa5d332</div><div id="tag31976" onclick="CopyToClipboard('tag31976');return false;" class="tag-decoration">nightly-1.6.4-beta.1</div><div id="tag3153" onclick="CopyToClipboard('tag3153');return false;" class="tag-decoration">nightly-v1</div><div id="tag28567" onclick="CopyToClipboard('tag28567');return false;" class="tag-decoration">nightly-v1.6</div><div id="tag21901" onclick="CopyToClipboard('tag21901');return false;" class="tag-decoration">nightly-v1.6.4</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/bazarr/commit/aa5d33227167433c10bc4cd0dab7f290fc211c92" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/49589497896" target="_blank">2026-12-15 16:27:40</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag22249" onclick="CopyToClipboard('tag22249');return false;" class="tag-decoration">release</div><div id="tag22991" onclick="CopyToClipboard('tag22991');return false;" class="tag-decoration">release-4a05992</div><div id="tag13587" onclick="CopyToClipboard('tag13587');return false;" class="tag-decoration">release-1.6.3</div><div id="tag18377" onclick="CopyToClipboard('tag18377');return false;" class="tag-decoration">release-v1</div><div id="tag4698" onclick="CopyToClipboard('tag4698');return false;" class="tag-decoration">release-v1.6</div><div id="tag1199" onclick="CopyToClipboard('tag1199');return false;" class="tag-decoration">release-v1.6.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/bazarr/commit/4a0599265cfc3bac3761ccc42ba5b135a1e0140d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/49403906187" target="_blank">2026-12-14 22:02:12</a></td></tr>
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
