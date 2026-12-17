---
hide:
  - toc
title: hotio/radarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/radarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/radarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/radarr/radarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag27025" onclick="CopyToClipboard('tag27025');return false;" class="tag-decoration">nightly</div><div id="tag8256" onclick="CopyToClipboard('tag8256');return false;" class="tag-decoration">nightly-8585f70</div><div id="tag3217" onclick="CopyToClipboard('tag3217');return false;" class="tag-decoration">nightly-7.1.2.11085</div></td><td>nightly</td><td><a href="https://github.com/hotio/radarr/commit/8585f7029092f3c68e6d4332621165fa32f53830" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/49963678385" target="_blank">2026-12-17 02:58:16</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag31204" onclick="CopyToClipboard('tag31204');return false;" class="tag-decoration">release</div><div id="tag22160" onclick="CopyToClipboard('tag22160');return false;" class="tag-decoration">release-6699cb7</div><div id="tag6208" onclick="CopyToClipboard('tag6208');return false;" class="tag-decoration">release-7.0.3.10918</div></td><td>master</td><td><a href="https://github.com/hotio/radarr/commit/6699cb7d3ba09366b5ce5188f195f1c92803c14b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/49963709273" target="_blank">2026-12-17 02:58:31</a></td></tr>
<tr><td><div id="tag4629" onclick="CopyToClipboard('tag4629');return false;" class="tag-decoration">testing</div><div id="tag26479" onclick="CopyToClipboard('tag26479');return false;" class="tag-decoration">testing-254f7e0</div><div id="tag16683" onclick="CopyToClipboard('tag16683');return false;" class="tag-decoration">testing-7.1.1.11035</div></td><td>develop</td><td><a href="https://github.com/hotio/radarr/commit/254f7e06ccc8cbfabe611ca1060098879a9dbeea" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/49963683537" target="_blank">2026-12-17 02:58:19</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="radarr" \
        -p 7878:7878 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="7878/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/radarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      radarr:
        container_name: radarr
        image: ghcr.io/hotio/radarr
        ports:
          - "7878:7878"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=7878/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
