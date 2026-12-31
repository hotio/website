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
<tr><td><div id="tag20473" onclick="CopyToClipboard('tag20473');return false;" class="tag-decoration">nightly</div><div id="tag23838" onclick="CopyToClipboard('tag23838');return false;" class="tag-decoration">nightly-12c62be</div><div id="tag4053" onclick="CopyToClipboard('tag4053');return false;" class="tag-decoration">nightly-4.0.0.5383</div></td><td>nightly</td><td><a href="https://github.com/hotio/lidarr/commit/12c62be9dd9d43efbd37856da15a61dd7ba1c79d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/52822013380" target="_blank">2026-12-30 19:19:12</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag18441" onclick="CopyToClipboard('tag18441');return false;" class="tag-decoration">release</div><div id="tag25672" onclick="CopyToClipboard('tag25672');return false;" class="tag-decoration">release-edeb206</div><div id="tag539" onclick="CopyToClipboard('tag539');return false;" class="tag-decoration">release-3.1.6.5079</div></td><td>master</td><td><a href="https://github.com/hotio/lidarr/commit/edeb206934c4c6079eb32b7cc9023526d0b964a2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/52874717238" target="_blank">2026-12-31 00:57:43</a></td></tr>
<tr><td><div id="tag15979" onclick="CopyToClipboard('tag15979');return false;" class="tag-decoration">testing</div><div id="tag26514" onclick="CopyToClipboard('tag26514');return false;" class="tag-decoration">testing-e11a60b</div><div id="tag25705" onclick="CopyToClipboard('tag25705');return false;" class="tag-decoration">testing-4.0.0.5292</div></td><td>develop</td><td><a href="https://github.com/hotio/lidarr/commit/e11a60bf2fc5a4e1b78f5cc5d43ee9ba70b1980a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/52742696693" target="_blank">2026-12-30 11:42:16</a></td></tr>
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
