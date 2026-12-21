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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag9999" onclick="CopyToClipboard('tag9999');return false;" class="tag-decoration">release</div><div id="tag31554" onclick="CopyToClipboard('tag31554');return false;" class="tag-decoration">release-043e461</div><div id="tag4124" onclick="CopyToClipboard('tag4124');return false;" class="tag-decoration">release-2.19.2</div><div id="tag3987" onclick="CopyToClipboard('tag3987');return false;" class="tag-decoration">release-v2</div><div id="tag2024" onclick="CopyToClipboard('tag2024');return false;" class="tag-decoration">release-v2.19</div><div id="tag16710" onclick="CopyToClipboard('tag16710');return false;" class="tag-decoration">release-v2.19.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/tautulli/commit/043e461f9e75e260d61e40411e131b0f4674b27b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/50378923521" target="_blank">2026-12-18 20:10:49</a></td></tr>
<tr><td><div id="tag27824" onclick="CopyToClipboard('tag27824');return false;" class="tag-decoration">testing</div><div id="tag15958" onclick="CopyToClipboard('tag15958');return false;" class="tag-decoration">testing-3ed1b5c</div><div id="tag32563" onclick="CopyToClipboard('tag32563');return false;" class="tag-decoration">testing-2.19.2</div><div id="tag8742" onclick="CopyToClipboard('tag8742');return false;" class="tag-decoration">testing-v2</div><div id="tag19435" onclick="CopyToClipboard('tag19435');return false;" class="tag-decoration">testing-v2.19</div><div id="tag27310" onclick="CopyToClipboard('tag27310');return false;" class="tag-decoration">testing-v2.19.2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/tautulli/commit/3ed1b5c07ca535f5e8e74b174567f951dcb88467" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/50378913572" target="_blank">2026-12-18 20:10:44</a></td></tr>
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
