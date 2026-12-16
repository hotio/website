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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag107" onclick="CopyToClipboard('tag107');return false;" class="tag-decoration">v2</div><div id="tag11507" onclick="CopyToClipboard('tag11507');return false;" class="tag-decoration">v2-791ade3</div><div id="tag27903" onclick="CopyToClipboard('tag27903');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag30661" onclick="CopyToClipboard('tag30661');return false;" class="tag-decoration">v2-v2</div><div id="tag26649" onclick="CopyToClipboard('tag26649');return false;" class="tag-decoration">v2-v2.3</div><div id="tag31242" onclick="CopyToClipboard('tag31242');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/791ade35a8660348d4bdf811a06b431e9a053368" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49888854543" target="_blank">2026-12-16 19:47:55</a></td></tr>
<tr><td><div id="tag15220" onclick="CopyToClipboard('tag15220');return false;" class="tag-decoration">v2-develop</div><div id="tag25507" onclick="CopyToClipboard('tag25507');return false;" class="tag-decoration">v2-develop-e70ac75</div><div id="tag31524" onclick="CopyToClipboard('tag31524');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag16171" onclick="CopyToClipboard('tag16171');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag20369" onclick="CopyToClipboard('tag20369');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag14279" onclick="CopyToClipboard('tag14279');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/e70ac7506cedaf86e5a4996fc6b22c22554b932e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49888862204" target="_blank">2026-12-16 19:47:57</a></td></tr>
<tr><td><div id="tag10465" onclick="CopyToClipboard('tag10465');return false;" class="tag-decoration">v3</div><div id="tag23139" onclick="CopyToClipboard('tag23139');return false;" class="tag-decoration">v3-b3e0551</div><div id="tag29917" onclick="CopyToClipboard('tag29917');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag23996" onclick="CopyToClipboard('tag23996');return false;" class="tag-decoration">v3-v3</div><div id="tag29131" onclick="CopyToClipboard('tag29131');return false;" class="tag-decoration">v3-v3.6</div><div id="tag27807" onclick="CopyToClipboard('tag27807');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/b3e05513f6e7dd133ff9398a5c1907243da25abe" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49888851145" target="_blank">2026-12-16 19:47:54</a></td></tr>
<tr><td><div id="tag26679" onclick="CopyToClipboard('tag26679');return false;" class="tag-decoration">v3-develop</div><div id="tag10195" onclick="CopyToClipboard('tag10195');return false;" class="tag-decoration">v3-develop-19d102d</div><div id="tag6203" onclick="CopyToClipboard('tag6203');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag30571" onclick="CopyToClipboard('tag30571');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag3909" onclick="CopyToClipboard('tag3909');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag14814" onclick="CopyToClipboard('tag14814');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/19d102dbdb5ff0f5d65eb8ca9704177ff6f80824" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49888878273" target="_blank">2026-12-16 19:48:02</a></td></tr>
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
