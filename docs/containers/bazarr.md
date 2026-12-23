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
<tr><td><div id="tag677" onclick="CopyToClipboard('tag677');return false;" class="tag-decoration">nightly</div><div id="tag9856" onclick="CopyToClipboard('tag9856');return false;" class="tag-decoration">nightly-2ba7026</div><div id="tag6425" onclick="CopyToClipboard('tag6425');return false;" class="tag-decoration">nightly-1.6.4-beta.9</div><div id="tag20306" onclick="CopyToClipboard('tag20306');return false;" class="tag-decoration">nightly-v1</div><div id="tag13150" onclick="CopyToClipboard('tag13150');return false;" class="tag-decoration">nightly-v1.6</div><div id="tag19683" onclick="CopyToClipboard('tag19683');return false;" class="tag-decoration">nightly-v1.6.4</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/bazarr/commit/2ba702640c71e3e5969c5b9166150d8091a17666" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/51341996498" target="_blank">2026-12-23 13:18:39</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag17471" onclick="CopyToClipboard('tag17471');return false;" class="tag-decoration">release</div><div id="tag24176" onclick="CopyToClipboard('tag24176');return false;" class="tag-decoration">release-b304441</div><div id="tag5597" onclick="CopyToClipboard('tag5597');return false;" class="tag-decoration">release-1.6.3</div><div id="tag7441" onclick="CopyToClipboard('tag7441');return false;" class="tag-decoration">release-v1</div><div id="tag31456" onclick="CopyToClipboard('tag31456');return false;" class="tag-decoration">release-v1.6</div><div id="tag13993" onclick="CopyToClipboard('tag13993');return false;" class="tag-decoration">release-v1.6.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/bazarr/commit/b3044413f7faa504256a3bbd04b942d4d329e883" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/51341974300" target="_blank">2026-12-23 13:18:31</a></td></tr>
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
