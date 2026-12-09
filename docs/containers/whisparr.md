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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag1743" onclick="CopyToClipboard('tag1743');return false;" class="tag-decoration">v2</div><div id="tag10074" onclick="CopyToClipboard('tag10074');return false;" class="tag-decoration">v2-02ca824</div><div id="tag20687" onclick="CopyToClipboard('tag20687');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag24976" onclick="CopyToClipboard('tag24976');return false;" class="tag-decoration">v2-v2</div><div id="tag14325" onclick="CopyToClipboard('tag14325');return false;" class="tag-decoration">v2-v2.3</div><div id="tag6403" onclick="CopyToClipboard('tag6403');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/02ca824505ef079220bf0392144ac3daa98912de" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47568553023" target="_blank">2026-12-05 20:59:18</a></td></tr>
<tr><td><div id="tag25024" onclick="CopyToClipboard('tag25024');return false;" class="tag-decoration">v2-develop</div><div id="tag31726" onclick="CopyToClipboard('tag31726');return false;" class="tag-decoration">v2-develop-0b202cd</div><div id="tag30455" onclick="CopyToClipboard('tag30455');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag28880" onclick="CopyToClipboard('tag28880');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag11470" onclick="CopyToClipboard('tag11470');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag20290" onclick="CopyToClipboard('tag20290');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/0b202cd446ae7627e2d00a87b13d7b6ad064f0d3" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/48424752298" target="_blank">2026-12-09 22:52:13</a></td></tr>
<tr><td><div id="tag31242" onclick="CopyToClipboard('tag31242');return false;" class="tag-decoration">v3</div><div id="tag11621" onclick="CopyToClipboard('tag11621');return false;" class="tag-decoration">v3-1f8af9d</div><div id="tag20322" onclick="CopyToClipboard('tag20322');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag6913" onclick="CopyToClipboard('tag6913');return false;" class="tag-decoration">v3-v3</div><div id="tag23155" onclick="CopyToClipboard('tag23155');return false;" class="tag-decoration">v3-v3.6</div><div id="tag11338" onclick="CopyToClipboard('tag11338');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/1f8af9d36c30e83b52e790a4626af812570a2c00" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/48424753948" target="_blank">2026-12-09 22:52:13</a></td></tr>
<tr><td><div id="tag22285" onclick="CopyToClipboard('tag22285');return false;" class="tag-decoration">v3-develop</div><div id="tag22809" onclick="CopyToClipboard('tag22809');return false;" class="tag-decoration">v3-develop-f3ec3d4</div><div id="tag30693" onclick="CopyToClipboard('tag30693');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag8917" onclick="CopyToClipboard('tag8917');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag7333" onclick="CopyToClipboard('tag7333');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag24202" onclick="CopyToClipboard('tag24202');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/f3ec3d477c6716cec43de3c2da68950ec922ccf4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/48424759256" target="_blank">2026-12-09 22:52:15</a></td></tr>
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
