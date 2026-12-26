---
hide:
  - toc
title: hotio/tautulli
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/tautulli){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/tautulli){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/tautulli/tautulli){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag31608" onclick="CopyToClipboard('tag31608');return false;" class="tag-decoration">release</div><div id="tag11796" onclick="CopyToClipboard('tag11796');return false;" class="tag-decoration">release-66b4588</div><div id="tag27219" onclick="CopyToClipboard('tag27219');return false;" class="tag-decoration">release-2.19.2</div><div id="tag32450" onclick="CopyToClipboard('tag32450');return false;" class="tag-decoration">release-v2</div><div id="tag16756" onclick="CopyToClipboard('tag16756');return false;" class="tag-decoration">release-v2.19</div><div id="tag29973" onclick="CopyToClipboard('tag29973');return false;" class="tag-decoration">release-v2.19.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/tautulli/commit/66b45881cbf1ffa05c362910fbe5eeae1a984a12" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/51404639293" target="_blank">2026-12-23 18:17:09</a></td></tr>
<tr><td><div id="tag4341" onclick="CopyToClipboard('tag4341');return false;" class="tag-decoration">testing</div><div id="tag6647" onclick="CopyToClipboard('tag6647');return false;" class="tag-decoration">testing-5746b72</div><div id="tag1030" onclick="CopyToClipboard('tag1030');return false;" class="tag-decoration">testing-2.19.2</div><div id="tag3157" onclick="CopyToClipboard('tag3157');return false;" class="tag-decoration">testing-v2</div><div id="tag15078" onclick="CopyToClipboard('tag15078');return false;" class="tag-decoration">testing-v2.19</div><div id="tag340" onclick="CopyToClipboard('tag340');return false;" class="tag-decoration">testing-v2.19.2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/tautulli/commit/5746b724085bcd398f9d2aba628d3548fb9ee202" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/51918149567" target="_blank">2026-12-26 07:53:18</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="tautulli" \
        -p 8181:8181 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="8181/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/tautulli
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      tautulli:
        container_name: tautulli
        image: ghcr.io/hotio/tautulli
        ports:
          - "8181:8181"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8181/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
