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
<tr><td><div id="tag20501" onclick="CopyToClipboard('tag20501');return false;" class="tag-decoration">nightly</div><div id="tag19104" onclick="CopyToClipboard('tag19104');return false;" class="tag-decoration">nightly-37c9955</div><div id="tag30017" onclick="CopyToClipboard('tag30017');return false;" class="tag-decoration">nightly-5.0.0.3190</div></td><td>develop/v5-nightly</td><td><a href="https://github.com/hotio/sonarr/commit/37c995509b03d52f4157db0d0ef409098fc3b583" target="_blank">Modified: meta.json, packages.txt</a></td><td><a href="https://github.com/hotio/sonarr/actions/runs/51910393815" target="_blank">2026-12-26 06:38:58</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag17660" onclick="CopyToClipboard('tag17660');return false;" class="tag-decoration">release</div><div id="tag14435" onclick="CopyToClipboard('tag14435');return false;" class="tag-decoration">release-eee6921</div><div id="tag1058" onclick="CopyToClipboard('tag1058');return false;" class="tag-decoration">release-4.0.20.3014</div></td><td>main/v4-stable</td><td><a href="https://github.com/hotio/sonarr/commit/eee6921424d14f49078079244c0b082999139740" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/sonarr/actions/runs/51971882443" target="_blank">2026-12-26 15:59:41</a></td></tr>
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
