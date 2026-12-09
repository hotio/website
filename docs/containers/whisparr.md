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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag31101" onclick="CopyToClipboard('tag31101');return false;" class="tag-decoration">v2</div><div id="tag15622" onclick="CopyToClipboard('tag15622');return false;" class="tag-decoration">v2-8acb98a</div><div id="tag27662" onclick="CopyToClipboard('tag27662');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag17854" onclick="CopyToClipboard('tag17854');return false;" class="tag-decoration">v2-v2</div><div id="tag31523" onclick="CopyToClipboard('tag31523');return false;" class="tag-decoration">v2-v2.3</div><div id="tag2670" onclick="CopyToClipboard('tag2670');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/8acb98a3b394fb4befdea229ef99b5275aacd31f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/48424753702" target="_blank">2026-12-09 22:52:13</a></td></tr>
<tr><td><div id="tag15079" onclick="CopyToClipboard('tag15079');return false;" class="tag-decoration">v2-develop</div><div id="tag18198" onclick="CopyToClipboard('tag18198');return false;" class="tag-decoration">v2-develop-0b202cd</div><div id="tag5727" onclick="CopyToClipboard('tag5727');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag6862" onclick="CopyToClipboard('tag6862');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag8016" onclick="CopyToClipboard('tag8016');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag1443" onclick="CopyToClipboard('tag1443');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/0b202cd446ae7627e2d00a87b13d7b6ad064f0d3" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/48424752298" target="_blank">2026-12-09 22:52:13</a></td></tr>
<tr><td><div id="tag4618" onclick="CopyToClipboard('tag4618');return false;" class="tag-decoration">v3</div><div id="tag26696" onclick="CopyToClipboard('tag26696');return false;" class="tag-decoration">v3-1f8af9d</div><div id="tag28660" onclick="CopyToClipboard('tag28660');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag5197" onclick="CopyToClipboard('tag5197');return false;" class="tag-decoration">v3-v3</div><div id="tag4390" onclick="CopyToClipboard('tag4390');return false;" class="tag-decoration">v3-v3.6</div><div id="tag32500" onclick="CopyToClipboard('tag32500');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/1f8af9d36c30e83b52e790a4626af812570a2c00" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/48424753948" target="_blank">2026-12-09 22:52:13</a></td></tr>
<tr><td><div id="tag627" onclick="CopyToClipboard('tag627');return false;" class="tag-decoration">v3-develop</div><div id="tag24849" onclick="CopyToClipboard('tag24849');return false;" class="tag-decoration">v3-develop-f3ec3d4</div><div id="tag16656" onclick="CopyToClipboard('tag16656');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag11937" onclick="CopyToClipboard('tag11937');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag7971" onclick="CopyToClipboard('tag7971');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag6780" onclick="CopyToClipboard('tag6780');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/f3ec3d477c6716cec43de3c2da68950ec922ccf4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/48424759256" target="_blank">2026-12-09 22:52:15</a></td></tr>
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
