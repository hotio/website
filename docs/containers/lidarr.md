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
<tr><td><div id="tag22163" onclick="CopyToClipboard('tag22163');return false;" class="tag-decoration">nightly</div><div id="tag5882" onclick="CopyToClipboard('tag5882');return false;" class="tag-decoration">nightly-f1cc2f1</div><div id="tag16291" onclick="CopyToClipboard('tag16291');return false;" class="tag-decoration">nightly-4.0.0.5326</div></td><td>nightly</td><td><a href="https://github.com/hotio/lidarr/commit/f1cc2f1df30187c6237b49075ddc691289e708c0" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/52742699784" target="_blank">2026-12-30 11:42:17</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag24276" onclick="CopyToClipboard('tag24276');return false;" class="tag-decoration">release</div><div id="tag5604" onclick="CopyToClipboard('tag5604');return false;" class="tag-decoration">release-02c1bf0</div><div id="tag32343" onclick="CopyToClipboard('tag32343');return false;" class="tag-decoration">release-3.1.6.5079</div></td><td>master</td><td><a href="https://github.com/hotio/lidarr/commit/02c1bf05e5a72a34d25187555786973db206bb04" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/52742694815" target="_blank">2026-12-30 11:42:15</a></td></tr>
<tr><td><div id="tag29792" onclick="CopyToClipboard('tag29792');return false;" class="tag-decoration">testing</div><div id="tag23648" onclick="CopyToClipboard('tag23648');return false;" class="tag-decoration">testing-e11a60b</div><div id="tag31619" onclick="CopyToClipboard('tag31619');return false;" class="tag-decoration">testing-4.0.0.5292</div></td><td>develop</td><td><a href="https://github.com/hotio/lidarr/commit/e11a60bf2fc5a4e1b78f5cc5d43ee9ba70b1980a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/52742696693" target="_blank">2026-12-30 11:42:16</a></td></tr>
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
