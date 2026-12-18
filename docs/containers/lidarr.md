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
<tr><td><div id="tag2886" onclick="CopyToClipboard('tag2886');return false;" class="tag-decoration">nightly</div><div id="tag14278" onclick="CopyToClipboard('tag14278');return false;" class="tag-decoration">nightly-648a5b0</div><div id="tag19330" onclick="CopyToClipboard('tag19330');return false;" class="tag-decoration">nightly-4.0.0.5294</div></td><td>nightly</td><td><a href="https://github.com/hotio/lidarr/commit/648a5b0c65aca95e9c3f271fb1a4495bbc55ee50" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/50200258408" target="_blank">2026-12-18 01:20:16</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag26494" onclick="CopyToClipboard('tag26494');return false;" class="tag-decoration">release</div><div id="tag24235" onclick="CopyToClipboard('tag24235');return false;" class="tag-decoration">release-5d14828</div><div id="tag4686" onclick="CopyToClipboard('tag4686');return false;" class="tag-decoration">release-3.1.6.5079</div></td><td>master</td><td><a href="https://github.com/hotio/lidarr/commit/5d14828bc9f90774c46495e1122933170849f959" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/50200173221" target="_blank">2026-12-18 01:19:41</a></td></tr>
<tr><td><div id="tag4113" onclick="CopyToClipboard('tag4113');return false;" class="tag-decoration">testing</div><div id="tag1057" onclick="CopyToClipboard('tag1057');return false;" class="tag-decoration">testing-a9c3695</div><div id="tag26046" onclick="CopyToClipboard('tag26046');return false;" class="tag-decoration">testing-4.0.0.5292</div></td><td>develop</td><td><a href="https://github.com/hotio/lidarr/commit/a9c369546a93c56aff5e949a129a0098ae00f471" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/50200154500" target="_blank">2026-12-18 01:19:33</a></td></tr>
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
