---
hide:
  - toc
title: hotio/radarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/radarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/radarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/radarr/radarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag13525" onclick="CopyToClipboard('tag13525');return false;" class="tag-decoration">nightly</div><div id="tag25501" onclick="CopyToClipboard('tag25501');return false;" class="tag-decoration">nightly-5eafa0d</div><div id="tag5284" onclick="CopyToClipboard('tag5284');return false;" class="tag-decoration">nightly-7.1.1.11003</div></td><td>nightly</td><td><a href="https://github.com/hotio/radarr/commit/5eafa0da9b5267b5077138ccd636d67f0ec0a9f8" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/47569145989" target="_blank">2026-12-05 21:05:18</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag32697" onclick="CopyToClipboard('tag32697');return false;" class="tag-decoration">release</div><div id="tag8344" onclick="CopyToClipboard('tag8344');return false;" class="tag-decoration">release-605bd6d</div><div id="tag24055" onclick="CopyToClipboard('tag24055');return false;" class="tag-decoration">release-7.0.3.10918</div></td><td>master</td><td><a href="https://github.com/hotio/radarr/commit/605bd6d69532feac15e344d9e6740277a5c52989" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/46997629654" target="_blank">2026-12-02 23:46:25</a></td></tr>
<tr><td><div id="tag7499" onclick="CopyToClipboard('tag7499');return false;" class="tag-decoration">testing</div><div id="tag23545" onclick="CopyToClipboard('tag23545');return false;" class="tag-decoration">testing-0a88b0e</div><div id="tag2086" onclick="CopyToClipboard('tag2086');return false;" class="tag-decoration">testing-7.1.0.10948</div></td><td>develop</td><td><a href="https://github.com/hotio/radarr/commit/0a88b0e9315810f36d62b0783470119a8bc4213e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/47569146688" target="_blank">2026-12-05 21:05:18</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="radarr" \
        -p 7878:7878 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="7878/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/radarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      radarr:
        container_name: radarr
        image: ghcr.io/hotio/radarr
        ports:
          - "7878:7878"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=7878/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
