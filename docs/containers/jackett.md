---
hide:
  - toc
title: hotio/jackett
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/jackett){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/jackett){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/jackett/jackett){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag28597" onclick="CopyToClipboard('tag28597');return false;" class="tag-decoration">release</div><div id="tag28334" onclick="CopyToClipboard('tag28334');return false;" class="tag-decoration">release-e68d094</div><div id="tag28619" onclick="CopyToClipboard('tag28619');return false;" class="tag-decoration">release-0.25.97</div><div id="tag12338" onclick="CopyToClipboard('tag12338');return false;" class="tag-decoration">release-v0</div><div id="tag26676" onclick="CopyToClipboard('tag26676');return false;" class="tag-decoration">release-v0.25</div><div id="tag6047" onclick="CopyToClipboard('tag6047');return false;" class="tag-decoration">release-v0.25.97</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/e68d09472cb354c96f543974010999a4646a3817" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/47500183866" target="_blank">2026-12-05 08:38:54</a></td></tr>
<tr><td><div id="tag29040" onclick="CopyToClipboard('tag29040');return false;" class="tag-decoration">testing</div><div id="tag20295" onclick="CopyToClipboard('tag20295');return false;" class="tag-decoration">testing-3b62f5f</div><div id="tag25558" onclick="CopyToClipboard('tag25558');return false;" class="tag-decoration">testing-0.25.97</div><div id="tag4867" onclick="CopyToClipboard('tag4867');return false;" class="tag-decoration">testing-v0</div><div id="tag12215" onclick="CopyToClipboard('tag12215');return false;" class="tag-decoration">testing-v0.25</div><div id="tag18960" onclick="CopyToClipboard('tag18960');return false;" class="tag-decoration">testing-v0.25.97</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/3b62f5f1c224a0e1daa8f883aefffe028499bd09" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/47500185091" target="_blank">2026-12-05 08:38:55</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="jackett" \
        -p 9117:9117 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9117/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/jackett
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      jackett:
        container_name: jackett
        image: ghcr.io/hotio/jackett
        ports:
          - "9117:9117"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9117/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
