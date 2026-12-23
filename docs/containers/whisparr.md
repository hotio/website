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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag20109" onclick="CopyToClipboard('tag20109');return false;" class="tag-decoration">v2</div><div id="tag11559" onclick="CopyToClipboard('tag11559');return false;" class="tag-decoration">v2-6c706ca</div><div id="tag30620" onclick="CopyToClipboard('tag30620');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag27200" onclick="CopyToClipboard('tag27200');return false;" class="tag-decoration">v2-v2</div><div id="tag28855" onclick="CopyToClipboard('tag28855');return false;" class="tag-decoration">v2-v2.3</div><div id="tag29040" onclick="CopyToClipboard('tag29040');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/6c706ca18b44f1166f18146513b544443f99410d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/51356342092" target="_blank">2026-12-23 14:29:09</a></td></tr>
<tr><td><div id="tag28293" onclick="CopyToClipboard('tag28293');return false;" class="tag-decoration">v2-develop</div><div id="tag23581" onclick="CopyToClipboard('tag23581');return false;" class="tag-decoration">v2-develop-fb31e24</div><div id="tag5670" onclick="CopyToClipboard('tag5670');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag7781" onclick="CopyToClipboard('tag7781');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag16196" onclick="CopyToClipboard('tag16196');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag10663" onclick="CopyToClipboard('tag10663');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/fb31e24d76cb9c82348d971e89fb9c0ed94e75e4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/51356343102" target="_blank">2026-12-23 14:29:09</a></td></tr>
<tr><td><div id="tag27647" onclick="CopyToClipboard('tag27647');return false;" class="tag-decoration">v3</div><div id="tag12988" onclick="CopyToClipboard('tag12988');return false;" class="tag-decoration">v3-f985a1a</div><div id="tag25544" onclick="CopyToClipboard('tag25544');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag9616" onclick="CopyToClipboard('tag9616');return false;" class="tag-decoration">v3-v3</div><div id="tag10972" onclick="CopyToClipboard('tag10972');return false;" class="tag-decoration">v3-v3.6</div><div id="tag26951" onclick="CopyToClipboard('tag26951');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/f985a1a661ea67c901949003e99b389164fb8f47" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/51356341415" target="_blank">2026-12-23 14:29:09</a></td></tr>
<tr><td><div id="tag29891" onclick="CopyToClipboard('tag29891');return false;" class="tag-decoration">v3-develop</div><div id="tag17044" onclick="CopyToClipboard('tag17044');return false;" class="tag-decoration">v3-develop-e229059</div><div id="tag18457" onclick="CopyToClipboard('tag18457');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag24713" onclick="CopyToClipboard('tag24713');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag23516" onclick="CopyToClipboard('tag23516');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag18094" onclick="CopyToClipboard('tag18094');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/e22905943fa0270ac96c87dde03cbf23fc7d8a41" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/51356336955" target="_blank">2026-12-23 14:29:08</a></td></tr>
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
