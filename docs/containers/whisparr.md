---
hide:
  - toc
title: hotio/whisparr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/whisparr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/whisparr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project v2](https://github.com/whisparr/whisparr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-link-16: Upstream Project v3](https://github.com/whisparr/whisparr-eros){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag2011" onclick="CopyToClipboard('tag2011');return false;" class="tag-decoration">v2</div><div id="tag25831" onclick="CopyToClipboard('tag25831');return false;" class="tag-decoration">v2-8acb98a</div><div id="tag25090" onclick="CopyToClipboard('tag25090');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag7210" onclick="CopyToClipboard('tag7210');return false;" class="tag-decoration">v2-v2</div><div id="tag11181" onclick="CopyToClipboard('tag11181');return false;" class="tag-decoration">v2-v2.3</div><div id="tag28308" onclick="CopyToClipboard('tag28308');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/8acb98a3b394fb4befdea229ef99b5275aacd31f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/48424753702" target="_blank">2026-12-09 22:52:13</a></td></tr>
<tr><td><div id="tag27602" onclick="CopyToClipboard('tag27602');return false;" class="tag-decoration">v2-develop</div><div id="tag13283" onclick="CopyToClipboard('tag13283');return false;" class="tag-decoration">v2-develop-0b202cd</div><div id="tag31328" onclick="CopyToClipboard('tag31328');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag29381" onclick="CopyToClipboard('tag29381');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag26722" onclick="CopyToClipboard('tag26722');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag11126" onclick="CopyToClipboard('tag11126');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/0b202cd446ae7627e2d00a87b13d7b6ad064f0d3" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/48424752298" target="_blank">2026-12-09 22:52:13</a></td></tr>
<tr><td><div id="tag17111" onclick="CopyToClipboard('tag17111');return false;" class="tag-decoration">v3</div><div id="tag10858" onclick="CopyToClipboard('tag10858');return false;" class="tag-decoration">v3-1f8af9d</div><div id="tag13715" onclick="CopyToClipboard('tag13715');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag8359" onclick="CopyToClipboard('tag8359');return false;" class="tag-decoration">v3-v3</div><div id="tag28564" onclick="CopyToClipboard('tag28564');return false;" class="tag-decoration">v3-v3.6</div><div id="tag24504" onclick="CopyToClipboard('tag24504');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/1f8af9d36c30e83b52e790a4626af812570a2c00" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/48424753948" target="_blank">2026-12-09 22:52:13</a></td></tr>
<tr><td><div id="tag21861" onclick="CopyToClipboard('tag21861');return false;" class="tag-decoration">v3-develop</div><div id="tag29510" onclick="CopyToClipboard('tag29510');return false;" class="tag-decoration">v3-develop-060cca8</div><div id="tag21767" onclick="CopyToClipboard('tag21767');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag29333" onclick="CopyToClipboard('tag29333');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag3892" onclick="CopyToClipboard('tag3892');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag2529" onclick="CopyToClipboard('tag2529');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/060cca8d18f3e53aefeef324971b3fd2d7c0768e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/48868938365" target="_blank">2026-12-11 20:27:08</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="whisparr" \
        -p 6969:6969 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="6969/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/whisparr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      whisparr:
        container_name: whisparr
        image: ghcr.io/hotio/whisparr
        ports:
          - "6969:6969"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=6969/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
