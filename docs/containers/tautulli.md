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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag578" onclick="CopyToClipboard('tag578');return false;" class="tag-decoration">release</div><div id="tag20849" onclick="CopyToClipboard('tag20849');return false;" class="tag-decoration">release-e7f6695</div><div id="tag3020" onclick="CopyToClipboard('tag3020');return false;" class="tag-decoration">release-2.19.2</div><div id="tag26954" onclick="CopyToClipboard('tag26954');return false;" class="tag-decoration">release-v2</div><div id="tag17143" onclick="CopyToClipboard('tag17143');return false;" class="tag-decoration">release-v2.19</div><div id="tag18423" onclick="CopyToClipboard('tag18423');return false;" class="tag-decoration">release-v2.19.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/tautulli/commit/e7f66957a4f49a1c952148fa3b3e2d93aa705b0c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/52873048598" target="_blank">2026-12-31 00:45:17</a></td></tr>
<tr><td><div id="tag17491" onclick="CopyToClipboard('tag17491');return false;" class="tag-decoration">testing</div><div id="tag21752" onclick="CopyToClipboard('tag21752');return false;" class="tag-decoration">testing-7dbc8fb</div><div id="tag25927" onclick="CopyToClipboard('tag25927');return false;" class="tag-decoration">testing-2.19.2</div><div id="tag23357" onclick="CopyToClipboard('tag23357');return false;" class="tag-decoration">testing-v2</div><div id="tag13847" onclick="CopyToClipboard('tag13847');return false;" class="tag-decoration">testing-v2.19</div><div id="tag14017" onclick="CopyToClipboard('tag14017');return false;" class="tag-decoration">testing-v2.19.2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/tautulli/commit/7dbc8fb04328c8df39dc8a0638e5a2deb8439ec7" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/52749022513" target="_blank">2026-12-30 12:22:14</a></td></tr>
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
