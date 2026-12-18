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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag1777" onclick="CopyToClipboard('tag1777');return false;" class="tag-decoration">v2</div><div id="tag25451" onclick="CopyToClipboard('tag25451');return false;" class="tag-decoration">v2-fdb9c13</div><div id="tag7281" onclick="CopyToClipboard('tag7281');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag16545" onclick="CopyToClipboard('tag16545');return false;" class="tag-decoration">v2-v2</div><div id="tag12399" onclick="CopyToClipboard('tag12399');return false;" class="tag-decoration">v2-v2.3</div><div id="tag3546" onclick="CopyToClipboard('tag3546');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/fdb9c13fee8d3f467ef3fbfa1eb95e0cd6aa1a3b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50213604291" target="_blank">2026-12-18 02:59:11</a></td></tr>
<tr><td><div id="tag11590" onclick="CopyToClipboard('tag11590');return false;" class="tag-decoration">v2-develop</div><div id="tag3883" onclick="CopyToClipboard('tag3883');return false;" class="tag-decoration">v2-develop-11cfe3f</div><div id="tag13580" onclick="CopyToClipboard('tag13580');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag26759" onclick="CopyToClipboard('tag26759');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag27846" onclick="CopyToClipboard('tag27846');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag23888" onclick="CopyToClipboard('tag23888');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/11cfe3f2565da471435a80cd6660a0c99c2303ab" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50213596923" target="_blank">2026-12-18 02:59:07</a></td></tr>
<tr><td><div id="tag25743" onclick="CopyToClipboard('tag25743');return false;" class="tag-decoration">v3</div><div id="tag15255" onclick="CopyToClipboard('tag15255');return false;" class="tag-decoration">v3-f2a9a89</div><div id="tag7078" onclick="CopyToClipboard('tag7078');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag4847" onclick="CopyToClipboard('tag4847');return false;" class="tag-decoration">v3-v3</div><div id="tag28679" onclick="CopyToClipboard('tag28679');return false;" class="tag-decoration">v3-v3.6</div><div id="tag10202" onclick="CopyToClipboard('tag10202');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/f2a9a89fb12440c1ec7d3fb29abf623bd3b012cf" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50213613219" target="_blank">2026-12-18 02:59:16</a></td></tr>
<tr><td><div id="tag6230" onclick="CopyToClipboard('tag6230');return false;" class="tag-decoration">v3-develop</div><div id="tag31633" onclick="CopyToClipboard('tag31633');return false;" class="tag-decoration">v3-develop-c652dc2</div><div id="tag31165" onclick="CopyToClipboard('tag31165');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag2180" onclick="CopyToClipboard('tag2180');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag7346" onclick="CopyToClipboard('tag7346');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag10324" onclick="CopyToClipboard('tag10324');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/c652dc26f0af6efa5af5a607773b60435ec0bde1" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50380204014" target="_blank">2026-12-18 20:18:13</a></td></tr>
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
