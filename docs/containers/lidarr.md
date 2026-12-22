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
<tr><td><div id="tag22116" onclick="CopyToClipboard('tag22116');return false;" class="tag-decoration">nightly</div><div id="tag3185" onclick="CopyToClipboard('tag3185');return false;" class="tag-decoration">nightly-2d042fc</div><div id="tag3644" onclick="CopyToClipboard('tag3644');return false;" class="tag-decoration">nightly-4.0.0.5326</div></td><td>nightly</td><td><a href="https://github.com/hotio/lidarr/commit/2d042fc89688d2fb9637149b7ad3611ecbada121" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/50965878111" target="_blank">2026-12-22 03:45:10</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag1619" onclick="CopyToClipboard('tag1619');return false;" class="tag-decoration">release</div><div id="tag13781" onclick="CopyToClipboard('tag13781');return false;" class="tag-decoration">release-c8266cc</div><div id="tag22463" onclick="CopyToClipboard('tag22463');return false;" class="tag-decoration">release-3.1.6.5079</div></td><td>master</td><td><a href="https://github.com/hotio/lidarr/commit/c8266ccfe70224e89e86122820948becf9f3638b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/50965884901" target="_blank">2026-12-22 03:45:13</a></td></tr>
<tr><td><div id="tag17652" onclick="CopyToClipboard('tag17652');return false;" class="tag-decoration">testing</div><div id="tag19209" onclick="CopyToClipboard('tag19209');return false;" class="tag-decoration">testing-f9855ce</div><div id="tag18972" onclick="CopyToClipboard('tag18972');return false;" class="tag-decoration">testing-4.0.0.5292</div></td><td>develop</td><td><a href="https://github.com/hotio/lidarr/commit/f9855ce87c53d377f50a2d30f84a7c36c72cb143" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/50965873178" target="_blank">2026-12-22 03:45:08</a></td></tr>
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
