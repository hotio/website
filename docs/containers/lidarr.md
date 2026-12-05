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
<tr><td><div id="tag32489" onclick="CopyToClipboard('tag32489');return false;" class="tag-decoration">nightly</div><div id="tag16041" onclick="CopyToClipboard('tag16041');return false;" class="tag-decoration">nightly-8577003</div><div id="tag6604" onclick="CopyToClipboard('tag6604');return false;" class="tag-decoration">nightly-4.0.0.5260</div></td><td>nightly</td><td><a href="https://github.com/hotio/lidarr/commit/8577003f51fccc873e95d9d768da6b6af37ca06b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/47093486835" target="_blank">2026-12-03 11:11:22</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag29396" onclick="CopyToClipboard('tag29396');return false;" class="tag-decoration">release</div><div id="tag18406" onclick="CopyToClipboard('tag18406');return false;" class="tag-decoration">release-45dec73</div><div id="tag31349" onclick="CopyToClipboard('tag31349');return false;" class="tag-decoration">release-3.1.6.5079</div></td><td>master</td><td><a href="https://github.com/hotio/lidarr/commit/45dec73a47b858b333da1c6999ededc15e640683" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/47093485021" target="_blank">2026-12-03 11:11:22</a></td></tr>
<tr><td><div id="tag8597" onclick="CopyToClipboard('tag8597');return false;" class="tag-decoration">testing</div><div id="tag30843" onclick="CopyToClipboard('tag30843');return false;" class="tag-decoration">testing-c8d5911</div><div id="tag238" onclick="CopyToClipboard('tag238');return false;" class="tag-decoration">testing-3.2.1.5196</div></td><td>develop</td><td><a href="https://github.com/hotio/lidarr/commit/c8d591143fe1e6969a15493d60d1f0aa5af15d2e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/47580476021" target="_blank">2026-12-05 23:05:10</a></td></tr>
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
