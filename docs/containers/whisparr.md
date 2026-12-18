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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag10885" onclick="CopyToClipboard('tag10885');return false;" class="tag-decoration">v2</div><div id="tag5213" onclick="CopyToClipboard('tag5213');return false;" class="tag-decoration">v2-fdb9c13</div><div id="tag20421" onclick="CopyToClipboard('tag20421');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag2520" onclick="CopyToClipboard('tag2520');return false;" class="tag-decoration">v2-v2</div><div id="tag3555" onclick="CopyToClipboard('tag3555');return false;" class="tag-decoration">v2-v2.3</div><div id="tag26826" onclick="CopyToClipboard('tag26826');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/fdb9c13fee8d3f467ef3fbfa1eb95e0cd6aa1a3b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50213604291" target="_blank">2026-12-18 02:59:11</a></td></tr>
<tr><td><div id="tag30267" onclick="CopyToClipboard('tag30267');return false;" class="tag-decoration">v2-develop</div><div id="tag14564" onclick="CopyToClipboard('tag14564');return false;" class="tag-decoration">v2-develop-4031510</div><div id="tag12806" onclick="CopyToClipboard('tag12806');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag7172" onclick="CopyToClipboard('tag7172');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag7938" onclick="CopyToClipboard('tag7938');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag22071" onclick="CopyToClipboard('tag22071');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/40315102b11761c567843afd41bea165c95b9745" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50380225002" target="_blank">2026-12-18 20:18:21</a></td></tr>
<tr><td><div id="tag10677" onclick="CopyToClipboard('tag10677');return false;" class="tag-decoration">v3</div><div id="tag32654" onclick="CopyToClipboard('tag32654');return false;" class="tag-decoration">v3-f2a9a89</div><div id="tag10861" onclick="CopyToClipboard('tag10861');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag27441" onclick="CopyToClipboard('tag27441');return false;" class="tag-decoration">v3-v3</div><div id="tag21935" onclick="CopyToClipboard('tag21935');return false;" class="tag-decoration">v3-v3.6</div><div id="tag5248" onclick="CopyToClipboard('tag5248');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/f2a9a89fb12440c1ec7d3fb29abf623bd3b012cf" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50213613219" target="_blank">2026-12-18 02:59:16</a></td></tr>
<tr><td><div id="tag24597" onclick="CopyToClipboard('tag24597');return false;" class="tag-decoration">v3-develop</div><div id="tag16466" onclick="CopyToClipboard('tag16466');return false;" class="tag-decoration">v3-develop-c652dc2</div><div id="tag26018" onclick="CopyToClipboard('tag26018');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag13324" onclick="CopyToClipboard('tag13324');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag8785" onclick="CopyToClipboard('tag8785');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag15341" onclick="CopyToClipboard('tag15341');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/c652dc26f0af6efa5af5a607773b60435ec0bde1" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50380204014" target="_blank">2026-12-18 20:18:13</a></td></tr>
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
