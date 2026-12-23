---
hide:
  - toc
title: hotio/whisparr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/whisparr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/whisparr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project v2](https://github.com/whisparr/whisparr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-link-16: Upstream Project v3](https://github.com/whisparr/whisparr-eros){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag30022" onclick="CopyToClipboard('tag30022');return false;" class="tag-decoration">v2</div><div id="tag10442" onclick="CopyToClipboard('tag10442');return false;" class="tag-decoration">v2-6c706ca</div><div id="tag7712" onclick="CopyToClipboard('tag7712');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag17716" onclick="CopyToClipboard('tag17716');return false;" class="tag-decoration">v2-v2</div><div id="tag12830" onclick="CopyToClipboard('tag12830');return false;" class="tag-decoration">v2-v2.3</div><div id="tag10584" onclick="CopyToClipboard('tag10584');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/6c706ca18b44f1166f18146513b544443f99410d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/51356342092" target="_blank">2026-12-23 14:29:09</a></td></tr>
<tr><td><div id="tag31105" onclick="CopyToClipboard('tag31105');return false;" class="tag-decoration">v2-develop</div><div id="tag8948" onclick="CopyToClipboard('tag8948');return false;" class="tag-decoration">v2-develop-fb31e24</div><div id="tag29723" onclick="CopyToClipboard('tag29723');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag11642" onclick="CopyToClipboard('tag11642');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag9958" onclick="CopyToClipboard('tag9958');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag5010" onclick="CopyToClipboard('tag5010');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/fb31e24d76cb9c82348d971e89fb9c0ed94e75e4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/51356343102" target="_blank">2026-12-23 14:29:09</a></td></tr>
<tr><td><div id="tag23514" onclick="CopyToClipboard('tag23514');return false;" class="tag-decoration">v3</div><div id="tag15538" onclick="CopyToClipboard('tag15538');return false;" class="tag-decoration">v3-d516d49</div><div id="tag29505" onclick="CopyToClipboard('tag29505');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag15709" onclick="CopyToClipboard('tag15709');return false;" class="tag-decoration">v3-v3</div><div id="tag3685" onclick="CopyToClipboard('tag3685');return false;" class="tag-decoration">v3-v3.6</div><div id="tag4481" onclick="CopyToClipboard('tag4481');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/d516d49cc2f36e29688f2c5059112987c563f9f4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50974267093" target="_blank">2026-12-22 04:41:47</a></td></tr>
<tr><td><div id="tag16511" onclick="CopyToClipboard('tag16511');return false;" class="tag-decoration">v3-develop</div><div id="tag14091" onclick="CopyToClipboard('tag14091');return false;" class="tag-decoration">v3-develop-e229059</div><div id="tag476" onclick="CopyToClipboard('tag476');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag17401" onclick="CopyToClipboard('tag17401');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag8879" onclick="CopyToClipboard('tag8879');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag30899" onclick="CopyToClipboard('tag30899');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/e22905943fa0270ac96c87dde03cbf23fc7d8a41" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/51356336955" target="_blank">2026-12-23 14:29:08</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="whisparr" \
        -p 6969:6969 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="6969/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/whisparr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      whisparr:
        container_name: whisparr
        image: ghcr.io/hotio/whisparr
        ports:
          - "6969:6969"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=6969/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
