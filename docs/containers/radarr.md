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
<tr><td><div id="tag5228" onclick="CopyToClipboard('tag5228');return false;" class="tag-decoration">nightly</div><div id="tag17790" onclick="CopyToClipboard('tag17790');return false;" class="tag-decoration">nightly-8585f70</div><div id="tag2627" onclick="CopyToClipboard('tag2627');return false;" class="tag-decoration">nightly-7.1.2.11085</div></td><td>nightly</td><td><a href="https://github.com/hotio/radarr/commit/8585f7029092f3c68e6d4332621165fa32f53830" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/49963678385" target="_blank">2026-12-17 02:58:16</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag11328" onclick="CopyToClipboard('tag11328');return false;" class="tag-decoration">release</div><div id="tag2573" onclick="CopyToClipboard('tag2573');return false;" class="tag-decoration">release-6699cb7</div><div id="tag27957" onclick="CopyToClipboard('tag27957');return false;" class="tag-decoration">release-7.0.3.10918</div></td><td>master</td><td><a href="https://github.com/hotio/radarr/commit/6699cb7d3ba09366b5ce5188f195f1c92803c14b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/49963709273" target="_blank">2026-12-17 02:58:31</a></td></tr>
<tr><td><div id="tag26228" onclick="CopyToClipboard('tag26228');return false;" class="tag-decoration">testing</div><div id="tag1092" onclick="CopyToClipboard('tag1092');return false;" class="tag-decoration">testing-a939246</div><div id="tag12571" onclick="CopyToClipboard('tag12571');return false;" class="tag-decoration">testing-7.1.1.11035</div></td><td>develop</td><td><a href="https://github.com/hotio/radarr/commit/a93924689001f3c7c1e7a1a3b4778e361028ac0b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/50189582938" target="_blank">2026-12-18 00:08:35</a></td></tr>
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
