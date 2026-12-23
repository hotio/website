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
<tr><td><div id="tag28128" onclick="CopyToClipboard('tag28128');return false;" class="tag-decoration">nightly</div><div id="tag17561" onclick="CopyToClipboard('tag17561');return false;" class="tag-decoration">nightly-de79dc2</div><div id="tag32102" onclick="CopyToClipboard('tag32102');return false;" class="tag-decoration">nightly-4.0.0.5326</div></td><td>nightly</td><td><a href="https://github.com/hotio/lidarr/commit/de79dc299709291296bfba34a463e0e810943c37" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/51360287487" target="_blank">2026-12-23 14:47:50</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag30999" onclick="CopyToClipboard('tag30999');return false;" class="tag-decoration">release</div><div id="tag29990" onclick="CopyToClipboard('tag29990');return false;" class="tag-decoration">release-3610fda</div><div id="tag20451" onclick="CopyToClipboard('tag20451');return false;" class="tag-decoration">release-3.1.6.5079</div></td><td>master</td><td><a href="https://github.com/hotio/lidarr/commit/3610fda3d68ecb62110381d177a5d354d6d8ab37" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/51360292123" target="_blank">2026-12-23 14:47:51</a></td></tr>
<tr><td><div id="tag29082" onclick="CopyToClipboard('tag29082');return false;" class="tag-decoration">testing</div><div id="tag9602" onclick="CopyToClipboard('tag9602');return false;" class="tag-decoration">testing-f394d67</div><div id="tag12971" onclick="CopyToClipboard('tag12971');return false;" class="tag-decoration">testing-4.0.0.5292</div></td><td>develop</td><td><a href="https://github.com/hotio/lidarr/commit/f394d67252a4174bc26d0639cb577fadb5abe156" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/51360298164" target="_blank">2026-12-23 14:47:53</a></td></tr>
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
