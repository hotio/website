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
<tr><td><div id="tag8811" onclick="CopyToClipboard('tag8811');return false;" class="tag-decoration">nightly</div><div id="tag30678" onclick="CopyToClipboard('tag30678');return false;" class="tag-decoration">nightly-c2db78c</div><div id="tag17898" onclick="CopyToClipboard('tag17898');return false;" class="tag-decoration">nightly-a60e1da63d94d28c417141ce49eeb25faaaf4b5a</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/seerr/commit/c2db78c0f5fe655f8cde59fa731283ea7787e5b8" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/seerr/actions/runs/48801712627" target="_blank">2026-12-11 14:22:48</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag14235" onclick="CopyToClipboard('tag14235');return false;" class="tag-decoration">release</div><div id="tag19303" onclick="CopyToClipboard('tag19303');return false;" class="tag-decoration">release-3379b61</div><div id="tag7980" onclick="CopyToClipboard('tag7980');return false;" class="tag-decoration">release-3.5.2</div><div id="tag2176" onclick="CopyToClipboard('tag2176');return false;" class="tag-decoration">release-v3</div><div id="tag4368" onclick="CopyToClipboard('tag4368');return false;" class="tag-decoration">release-v3.5</div><div id="tag19697" onclick="CopyToClipboard('tag19697');return false;" class="tag-decoration">release-v3.5.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/seerr/commit/3379b615112fe35370b216df74a3ca2273adfb93" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/seerr/actions/runs/48801726859" target="_blank">2026-12-11 14:22:53</a></td></tr>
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
