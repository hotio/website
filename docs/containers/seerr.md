---
hide:
  - toc
title: hotio/seerr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/seerr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/seerr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/seerr-team/seerr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag16411" onclick="CopyToClipboard('tag16411');return false;" class="tag-decoration">nightly</div><div id="tag30625" onclick="CopyToClipboard('tag30625');return false;" class="tag-decoration">nightly-8da5057</div><div id="tag15694" onclick="CopyToClipboard('tag15694');return false;" class="tag-decoration">nightly-a60e1da63d94d28c417141ce49eeb25faaaf4b5a</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/seerr/commit/8da505705478fb592a6a520a77e8728be1311236" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/seerr/actions/runs/49405075728" target="_blank">2026-12-14 22:08:12</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag4082" onclick="CopyToClipboard('tag4082');return false;" class="tag-decoration">release</div><div id="tag18474" onclick="CopyToClipboard('tag18474');return false;" class="tag-decoration">release-6be3fc9</div><div id="tag10899" onclick="CopyToClipboard('tag10899');return false;" class="tag-decoration">release-3.5.2</div><div id="tag23827" onclick="CopyToClipboard('tag23827');return false;" class="tag-decoration">release-v3</div><div id="tag14433" onclick="CopyToClipboard('tag14433');return false;" class="tag-decoration">release-v3.5</div><div id="tag4794" onclick="CopyToClipboard('tag4794');return false;" class="tag-decoration">release-v3.5.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/seerr/commit/6be3fc9c3a4fdfef6a83d338f7ba4279905ef88a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/seerr/actions/runs/49405086810" target="_blank">2026-12-14 22:08:16</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="seerr" \
        -p 5055:5055 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="5055/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/seerr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      seerr:
        container_name: seerr
        image: ghcr.io/hotio/seerr
        ports:
          - "5055:5055"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=5055/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
