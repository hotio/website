---
hide:
  - toc
title: hotio/sonarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/sonarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/sonarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/sonarr/sonarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag22244" onclick="CopyToClipboard('tag22244');return false;" class="tag-decoration">nightly</div><div id="tag11000" onclick="CopyToClipboard('tag11000');return false;" class="tag-decoration">nightly-d9ff81a</div><div id="tag17328" onclick="CopyToClipboard('tag17328');return false;" class="tag-decoration">nightly-5.0.0.3250</div></td><td>develop/v5-nightly</td><td><a href="https://github.com/hotio/sonarr/commit/d9ff81a4ab521d014953951d7200f99b196de13d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sonarr/actions/runs/52619967679" target="_blank">2026-12-29 21:42:15</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag27958" onclick="CopyToClipboard('tag27958');return false;" class="tag-decoration">release</div><div id="tag11996" onclick="CopyToClipboard('tag11996');return false;" class="tag-decoration">release-eee6921</div><div id="tag30862" onclick="CopyToClipboard('tag30862');return false;" class="tag-decoration">release-4.0.20.3014</div></td><td>main/v4-stable</td><td><a href="https://github.com/hotio/sonarr/commit/eee6921424d14f49078079244c0b082999139740" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/sonarr/actions/runs/51971882443" target="_blank">2026-12-26 15:59:41</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="sonarr" \
        -p 8989:8989 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="8989/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/sonarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      sonarr:
        container_name: sonarr
        image: ghcr.io/hotio/sonarr
        ports:
          - "8989:8989"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8989/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
