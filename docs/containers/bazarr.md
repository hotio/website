---
hide:
  - toc
title: hotio/bazarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/bazarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/bazarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/morpheus65535/bazarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag2645" onclick="CopyToClipboard('tag2645');return false;" class="tag-decoration">nightly</div><div id="tag333" onclick="CopyToClipboard('tag333');return false;" class="tag-decoration">nightly-ba41f4a</div><div id="tag29823" onclick="CopyToClipboard('tag29823');return false;" class="tag-decoration">nightly-1.6.3-beta.53</div><div id="tag20602" onclick="CopyToClipboard('tag20602');return false;" class="tag-decoration">nightly-v1</div><div id="tag31343" onclick="CopyToClipboard('tag31343');return false;" class="tag-decoration">nightly-v1.6</div><div id="tag5920" onclick="CopyToClipboard('tag5920');return false;" class="tag-decoration">nightly-v1.6.3</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/bazarr/commit/ba41f4a4d69ffa021b50dbd874d5c06406f0bd14" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/48344273219" target="_blank">2026-12-09 16:04:02</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag19176" onclick="CopyToClipboard('tag19176');return false;" class="tag-decoration">release</div><div id="tag383" onclick="CopyToClipboard('tag383');return false;" class="tag-decoration">release-e2e8a07</div><div id="tag19705" onclick="CopyToClipboard('tag19705');return false;" class="tag-decoration">release-1.6.2</div><div id="tag169" onclick="CopyToClipboard('tag169');return false;" class="tag-decoration">release-v1</div><div id="tag24954" onclick="CopyToClipboard('tag24954');return false;" class="tag-decoration">release-v1.6</div><div id="tag6521" onclick="CopyToClipboard('tag6521');return false;" class="tag-decoration">release-v1.6.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/bazarr/commit/e2e8a07767c62f3e95baeae7c088a249a0e4c8c8" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/48344263451" target="_blank">2026-12-09 16:03:59</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="bazarr" \
        -p 6767:6767 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="6767/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/bazarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      bazarr:
        container_name: bazarr
        image: ghcr.io/hotio/bazarr
        ports:
          - "6767:6767"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=6767/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
