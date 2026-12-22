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
<tr><td><div id="tag9837" onclick="CopyToClipboard('tag9837');return false;" class="tag-decoration">nightly</div><div id="tag10602" onclick="CopyToClipboard('tag10602');return false;" class="tag-decoration">nightly-2d042fc</div><div id="tag48" onclick="CopyToClipboard('tag48');return false;" class="tag-decoration">nightly-4.0.0.5326</div></td><td>nightly</td><td><a href="https://github.com/hotio/lidarr/commit/2d042fc89688d2fb9637149b7ad3611ecbada121" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/50965878111" target="_blank">2026-12-22 03:45:10</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag6767" onclick="CopyToClipboard('tag6767');return false;" class="tag-decoration">release</div><div id="tag20424" onclick="CopyToClipboard('tag20424');return false;" class="tag-decoration">release-c8266cc</div><div id="tag7213" onclick="CopyToClipboard('tag7213');return false;" class="tag-decoration">release-3.1.6.5079</div></td><td>master</td><td><a href="https://github.com/hotio/lidarr/commit/c8266ccfe70224e89e86122820948becf9f3638b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/50965884901" target="_blank">2026-12-22 03:45:13</a></td></tr>
<tr><td><div id="tag1663" onclick="CopyToClipboard('tag1663');return false;" class="tag-decoration">testing</div><div id="tag32143" onclick="CopyToClipboard('tag32143');return false;" class="tag-decoration">testing-ec8fa24</div><div id="tag8060" onclick="CopyToClipboard('tag8060');return false;" class="tag-decoration">testing-4.0.0.5292</div></td><td>develop</td><td><a href="https://github.com/hotio/lidarr/commit/ec8fa2497d4e73dc35ea29b6b27adc3d4864159e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/50373321941" target="_blank">2026-12-18 19:37:32</a></td></tr>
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
