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
<tr><td><div id="tag4183" onclick="CopyToClipboard('tag4183');return false;" class="tag-decoration">nightly</div><div id="tag31735" onclick="CopyToClipboard('tag31735');return false;" class="tag-decoration">nightly-1898336</div><div id="tag6651" onclick="CopyToClipboard('tag6651');return false;" class="tag-decoration">nightly-4.0.0.5294</div></td><td>nightly</td><td><a href="https://github.com/hotio/lidarr/commit/189833631ef3485314cc0184fb7ac42e20071d19" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/48398059370" target="_blank">2026-12-09 20:28:25</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag13717" onclick="CopyToClipboard('tag13717');return false;" class="tag-decoration">release</div><div id="tag25892" onclick="CopyToClipboard('tag25892');return false;" class="tag-decoration">release-8d24a23</div><div id="tag30128" onclick="CopyToClipboard('tag30128');return false;" class="tag-decoration">release-3.1.6.5079</div></td><td>master</td><td><a href="https://github.com/hotio/lidarr/commit/8d24a23d88177c1670f391c81bd4ee9afd91da32" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/47580477005" target="_blank">2026-12-05 23:05:10</a></td></tr>
<tr><td><div id="tag30969" onclick="CopyToClipboard('tag30969');return false;" class="tag-decoration">testing</div><div id="tag3829" onclick="CopyToClipboard('tag3829');return false;" class="tag-decoration">testing-663bcfe</div><div id="tag27067" onclick="CopyToClipboard('tag27067');return false;" class="tag-decoration">testing-4.0.0.5292</div></td><td>develop</td><td><a href="https://github.com/hotio/lidarr/commit/663bcfe8753ca063bcecff88c02587593c143f43" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/48398058028" target="_blank">2026-12-09 20:28:25</a></td></tr>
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
