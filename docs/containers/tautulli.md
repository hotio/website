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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag21291" onclick="CopyToClipboard('tag21291');return false;" class="tag-decoration">release</div><div id="tag4425" onclick="CopyToClipboard('tag4425');return false;" class="tag-decoration">release-66b4588</div><div id="tag15133" onclick="CopyToClipboard('tag15133');return false;" class="tag-decoration">release-2.19.2</div><div id="tag19653" onclick="CopyToClipboard('tag19653');return false;" class="tag-decoration">release-v2</div><div id="tag18412" onclick="CopyToClipboard('tag18412');return false;" class="tag-decoration">release-v2.19</div><div id="tag18605" onclick="CopyToClipboard('tag18605');return false;" class="tag-decoration">release-v2.19.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/tautulli/commit/66b45881cbf1ffa05c362910fbe5eeae1a984a12" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/51404639293" target="_blank">2026-12-23 18:17:09</a></td></tr>
<tr><td><div id="tag7362" onclick="CopyToClipboard('tag7362');return false;" class="tag-decoration">testing</div><div id="tag20645" onclick="CopyToClipboard('tag20645');return false;" class="tag-decoration">testing-8bbaa5d</div><div id="tag21879" onclick="CopyToClipboard('tag21879');return false;" class="tag-decoration">testing-2.19.2</div><div id="tag19991" onclick="CopyToClipboard('tag19991');return false;" class="tag-decoration">testing-v2</div><div id="tag10487" onclick="CopyToClipboard('tag10487');return false;" class="tag-decoration">testing-v2.19</div><div id="tag30234" onclick="CopyToClipboard('tag30234');return false;" class="tag-decoration">testing-v2.19.2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/tautulli/commit/8bbaa5d761c8449239952d07b8f7c18369f297aa" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/51404646975" target="_blank">2026-12-23 18:17:12</a></td></tr>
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
