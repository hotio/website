---
hide:
  - toc
title: hotio/lidarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/lidarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/lidarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/lidarr/lidarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag15131" onclick="CopyToClipboard('tag15131');return false;" class="tag-decoration">nightly</div><div id="tag17689" onclick="CopyToClipboard('tag17689');return false;" class="tag-decoration">nightly-741144c</div><div id="tag2410" onclick="CopyToClipboard('tag2410');return false;" class="tag-decoration">nightly-4.0.0.5294</div></td><td>nightly</td><td><a href="https://github.com/hotio/lidarr/commit/741144c7a064bb7d28dd4f4bec186f2c9bd158f7" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/49956805150" target="_blank">2026-12-17 02:09:09</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag27491" onclick="CopyToClipboard('tag27491');return false;" class="tag-decoration">release</div><div id="tag14241" onclick="CopyToClipboard('tag14241');return false;" class="tag-decoration">release-4b38fac</div><div id="tag66" onclick="CopyToClipboard('tag66');return false;" class="tag-decoration">release-3.1.6.5079</div></td><td>master</td><td><a href="https://github.com/hotio/lidarr/commit/4b38fac3d61a82f4f15a48b2af6ec727d3a47f29" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/49911047193" target="_blank">2026-12-16 21:37:16</a></td></tr>
<tr><td><div id="tag28902" onclick="CopyToClipboard('tag28902');return false;" class="tag-decoration">testing</div><div id="tag30259" onclick="CopyToClipboard('tag30259');return false;" class="tag-decoration">testing-c69da23</div><div id="tag24899" onclick="CopyToClipboard('tag24899');return false;" class="tag-decoration">testing-4.0.0.5292</div></td><td>develop</td><td><a href="https://github.com/hotio/lidarr/commit/c69da233a10dc7733dc5c6a012db27730d7d493f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/49956816240" target="_blank">2026-12-17 02:09:13</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="lidarr" \
        -p 8686:8686 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="8686/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/lidarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      lidarr:
        container_name: lidarr
        image: ghcr.io/hotio/lidarr
        ports:
          - "8686:8686"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8686/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
