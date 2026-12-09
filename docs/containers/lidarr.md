---
hide:
  - toc
title: hotio/lidarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/lidarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/lidarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/lidarr/lidarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag8182" onclick="CopyToClipboard('tag8182');return false;" class="tag-decoration">nightly</div><div id="tag18705" onclick="CopyToClipboard('tag18705');return false;" class="tag-decoration">nightly-1898336</div><div id="tag27971" onclick="CopyToClipboard('tag27971');return false;" class="tag-decoration">nightly-4.0.0.5294</div></td><td>nightly</td><td><a href="https://github.com/hotio/lidarr/commit/189833631ef3485314cc0184fb7ac42e20071d19" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/48398059370" target="_blank">2026-12-09 20:28:25</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag28103" onclick="CopyToClipboard('tag28103');return false;" class="tag-decoration">release</div><div id="tag22656" onclick="CopyToClipboard('tag22656');return false;" class="tag-decoration">release-c44dd94</div><div id="tag8089" onclick="CopyToClipboard('tag8089');return false;" class="tag-decoration">release-3.1.6.5079</div></td><td>master</td><td><a href="https://github.com/hotio/lidarr/commit/c44dd946298163145deb7fa9c397ae7dab46bea6" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/48398074481" target="_blank">2026-12-09 20:28:31</a></td></tr>
<tr><td><div id="tag29252" onclick="CopyToClipboard('tag29252');return false;" class="tag-decoration">testing</div><div id="tag3338" onclick="CopyToClipboard('tag3338');return false;" class="tag-decoration">testing-663bcfe</div><div id="tag22522" onclick="CopyToClipboard('tag22522');return false;" class="tag-decoration">testing-4.0.0.5292</div></td><td>develop</td><td><a href="https://github.com/hotio/lidarr/commit/663bcfe8753ca063bcecff88c02587593c143f43" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/48398058028" target="_blank">2026-12-09 20:28:25</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="lidarr" \
        -p 8686:8686 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="8686/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/lidarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      lidarr:
        container_name: lidarr
        image: ghcr.io/hotio/lidarr
        ports:
          - "8686:8686"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8686/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
