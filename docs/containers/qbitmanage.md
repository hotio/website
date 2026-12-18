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
<tr><td><div id="tag9321" onclick="CopyToClipboard('tag9321');return false;" class="tag-decoration">nightly</div><div id="tag19849" onclick="CopyToClipboard('tag19849');return false;" class="tag-decoration">nightly-a86dbca</div><div id="tag11364" onclick="CopyToClipboard('tag11364');return false;" class="tag-decoration">nightly-d7e4ac284e09ada9099f02e336e37d245334e2c3</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/qbitmanage/commit/a86dbcac6106c39fff626dc12125f7a6f364a2eb" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/50249941867" target="_blank">2026-12-18 07:39:37</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag29218" onclick="CopyToClipboard('tag29218');return false;" class="tag-decoration">release</div><div id="tag10056" onclick="CopyToClipboard('tag10056');return false;" class="tag-decoration">release-efaa4b0</div><div id="tag20415" onclick="CopyToClipboard('tag20415');return false;" class="tag-decoration">release-5.0.0</div><div id="tag1496" onclick="CopyToClipboard('tag1496');return false;" class="tag-decoration">release-v5</div><div id="tag27445" onclick="CopyToClipboard('tag27445');return false;" class="tag-decoration">release-v5.0</div><div id="tag26886" onclick="CopyToClipboard('tag26886');return false;" class="tag-decoration">release-v5.0.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/qbitmanage/commit/efaa4b0e97ae0742184730f7bd690d7b05e8faf6" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/50198803015" target="_blank">2026-12-18 01:10:02</a></td></tr>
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
