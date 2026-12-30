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
<tr><td><div id="tag20184" onclick="CopyToClipboard('tag20184');return false;" class="tag-decoration">nightly</div><div id="tag13477" onclick="CopyToClipboard('tag13477');return false;" class="tag-decoration">nightly-f35dfd2</div><div id="tag11309" onclick="CopyToClipboard('tag11309');return false;" class="tag-decoration">nightly-1.6.4-beta.15</div><div id="tag17251" onclick="CopyToClipboard('tag17251');return false;" class="tag-decoration">nightly-v1</div><div id="tag26349" onclick="CopyToClipboard('tag26349');return false;" class="tag-decoration">nightly-v1.6</div><div id="tag127" onclick="CopyToClipboard('tag127');return false;" class="tag-decoration">nightly-v1.6.4</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/bazarr/commit/f35dfd2937de316f463ca3c7055d59ae67b88cf5" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/52705173342" target="_blank">2026-12-30 07:42:07</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag18539" onclick="CopyToClipboard('tag18539');return false;" class="tag-decoration">release</div><div id="tag19440" onclick="CopyToClipboard('tag19440');return false;" class="tag-decoration">release-d1ebe0f</div><div id="tag19204" onclick="CopyToClipboard('tag19204');return false;" class="tag-decoration">release-1.6.3</div><div id="tag29989" onclick="CopyToClipboard('tag29989');return false;" class="tag-decoration">release-v1</div><div id="tag13779" onclick="CopyToClipboard('tag13779');return false;" class="tag-decoration">release-v1.6</div><div id="tag13344" onclick="CopyToClipboard('tag13344');return false;" class="tag-decoration">release-v1.6.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/bazarr/commit/d1ebe0f3b3f654ab874db108511127f245d75e25" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/51900090878" target="_blank">2026-12-26 05:00:35</a></td></tr>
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
