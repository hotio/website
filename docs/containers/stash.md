---
hide:
  - toc
title: hotio/stash
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/stash){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/stash){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/stashapp/stash){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag19473" onclick="CopyToClipboard('tag19473');return false;" class="tag-decoration">nightly</div><div id="tag31052" onclick="CopyToClipboard('tag31052');return false;" class="tag-decoration">nightly-f0713e0</div><div id="tag2194" onclick="CopyToClipboard('tag2194');return false;" class="tag-decoration">nightly-75b77a43143949991b9298c8727a349e92339368</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/f0713e0cef5d485d3253f67ce0f4903e133f8ac5" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/49183836745" target="_blank">2026-12-14 00:15:48</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag21597" onclick="CopyToClipboard('tag21597');return false;" class="tag-decoration">release</div><div id="tag11960" onclick="CopyToClipboard('tag11960');return false;" class="tag-decoration">release-e3b1077</div><div id="tag5341" onclick="CopyToClipboard('tag5341');return false;" class="tag-decoration">release-0.32.1</div><div id="tag31583" onclick="CopyToClipboard('tag31583');return false;" class="tag-decoration">release-v0</div><div id="tag12609" onclick="CopyToClipboard('tag12609');return false;" class="tag-decoration">release-v0.32</div><div id="tag29749" onclick="CopyToClipboard('tag29749');return false;" class="tag-decoration">release-v0.32.1</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/e3b10772a980e2fca4a16ebf7023d91439d5e13a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/49086138928" target="_blank">2026-12-13 08:16:09</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="stash" \
        -p 9999:9999 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9999/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/stash
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      stash:
        container_name: stash
        image: ghcr.io/hotio/stash
        ports:
          - "9999:9999"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9999/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
