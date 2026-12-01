---
hide:
  - toc
title: hotio/qbitmanage
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/qbitmanage){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/qbitmanage){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/StuffAnThings/qbit_manage){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag4558" onclick="CopyToClipboard('tag4558');return false;" class="tag-decoration">nightly</div><div id="tag28876" onclick="CopyToClipboard('tag28876');return false;" class="tag-decoration">nightly-4d0124c</div><div id="tag17352" onclick="CopyToClipboard('tag17352');return false;" class="tag-decoration">nightly-492118749933111f069e25a0e379e5dd1021bef9</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/qbitmanage/commit/4d0124c5dcdf19d603e32df6de886a268244b1ac" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/46659794485" target="_blank">2026-12-01 13:45:41</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag27133" onclick="CopyToClipboard('tag27133');return false;" class="tag-decoration">release</div><div id="tag17009" onclick="CopyToClipboard('tag17009');return false;" class="tag-decoration">release-604549f</div><div id="tag27822" onclick="CopyToClipboard('tag27822');return false;" class="tag-decoration">release-5.0.0</div><div id="tag6644" onclick="CopyToClipboard('tag6644');return false;" class="tag-decoration">release-v5</div><div id="tag24190" onclick="CopyToClipboard('tag24190');return false;" class="tag-decoration">release-v5.0</div><div id="tag5015" onclick="CopyToClipboard('tag5015');return false;" class="tag-decoration">release-v5.0.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/qbitmanage/commit/604549f86031c979b6c951b4946c85b7c50e400f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/46659806862" target="_blank">2026-12-01 13:45:46</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="qbitmanage" \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="8080/tcp" \ #(3)!
        -e ARGS="" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/qbitmanage
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      qbitmanage:
        container_name: qbitmanage
        image: ghcr.io/hotio/qbitmanage
        ports:
          - "8080:8080"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8080/tcp #(3)!
          - ARGS
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
