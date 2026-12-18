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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag1004" onclick="CopyToClipboard('tag1004');return false;" class="tag-decoration">v2</div><div id="tag32755" onclick="CopyToClipboard('tag32755');return false;" class="tag-decoration">v2-fdb9c13</div><div id="tag25095" onclick="CopyToClipboard('tag25095');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag27924" onclick="CopyToClipboard('tag27924');return false;" class="tag-decoration">v2-v2</div><div id="tag19222" onclick="CopyToClipboard('tag19222');return false;" class="tag-decoration">v2-v2.3</div><div id="tag12095" onclick="CopyToClipboard('tag12095');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/fdb9c13fee8d3f467ef3fbfa1eb95e0cd6aa1a3b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50213604291" target="_blank">2026-12-18 02:59:11</a></td></tr>
<tr><td><div id="tag1231" onclick="CopyToClipboard('tag1231');return false;" class="tag-decoration">v2-develop</div><div id="tag11179" onclick="CopyToClipboard('tag11179');return false;" class="tag-decoration">v2-develop-4031510</div><div id="tag3865" onclick="CopyToClipboard('tag3865');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag5232" onclick="CopyToClipboard('tag5232');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag31199" onclick="CopyToClipboard('tag31199');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag3533" onclick="CopyToClipboard('tag3533');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/40315102b11761c567843afd41bea165c95b9745" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50380225002" target="_blank">2026-12-18 20:18:21</a></td></tr>
<tr><td><div id="tag19677" onclick="CopyToClipboard('tag19677');return false;" class="tag-decoration">v3</div><div id="tag24404" onclick="CopyToClipboard('tag24404');return false;" class="tag-decoration">v3-dea4031</div><div id="tag7829" onclick="CopyToClipboard('tag7829');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag557" onclick="CopyToClipboard('tag557');return false;" class="tag-decoration">v3-v3</div><div id="tag28229" onclick="CopyToClipboard('tag28229');return false;" class="tag-decoration">v3-v3.6</div><div id="tag31138" onclick="CopyToClipboard('tag31138');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/dea4031d8d451d9364dbf075cef2754e13f1a798" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50380192480" target="_blank">2026-12-18 20:18:09</a></td></tr>
<tr><td><div id="tag27278" onclick="CopyToClipboard('tag27278');return false;" class="tag-decoration">v3-develop</div><div id="tag8713" onclick="CopyToClipboard('tag8713');return false;" class="tag-decoration">v3-develop-c652dc2</div><div id="tag10920" onclick="CopyToClipboard('tag10920');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag6996" onclick="CopyToClipboard('tag6996');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag18546" onclick="CopyToClipboard('tag18546');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag22473" onclick="CopyToClipboard('tag22473');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/c652dc26f0af6efa5af5a607773b60435ec0bde1" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50380204014" target="_blank">2026-12-18 20:18:13</a></td></tr>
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
