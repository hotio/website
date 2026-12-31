---
hide:
  - toc
title: hotio/sabnzbd
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/sabnzbd/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag32393" onclick="CopyToClipboard('tag32393');return false;" class="tag-decoration">nightly</div><div id="tag14002" onclick="CopyToClipboard('tag14002');return false;" class="tag-decoration">nightly-2ac6093</div><div id="tag4939" onclick="CopyToClipboard('tag4939');return false;" class="tag-decoration">nightly-37e30d3d5f4931fb45a895e985c9a3b021f2ee19</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/2ac6093a7be30ff10ed391dd6d85a205a75a6a3b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/53016475731" target="_blank">2026-12-31 18:24:02</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag28681" onclick="CopyToClipboard('tag28681');return false;" class="tag-decoration">release</div><div id="tag30287" onclick="CopyToClipboard('tag30287');return false;" class="tag-decoration">release-73abc74</div><div id="tag24817" onclick="CopyToClipboard('tag24817');return false;" class="tag-decoration">release-5.2.1</div><div id="tag10927" onclick="CopyToClipboard('tag10927');return false;" class="tag-decoration">release-v5</div><div id="tag17749" onclick="CopyToClipboard('tag17749');return false;" class="tag-decoration">release-v5.2</div><div id="tag28288" onclick="CopyToClipboard('tag28288');return false;" class="tag-decoration">release-v5.2.1</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/73abc749cfae861d175ab838305eeb6cbd0fb184" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52846785384" target="_blank">2026-12-30 21:48:09</a></td></tr>
<tr><td><div id="tag2120" onclick="CopyToClipboard('tag2120');return false;" class="tag-decoration">testing</div><div id="tag20701" onclick="CopyToClipboard('tag20701');return false;" class="tag-decoration">testing-61e4124</div><div id="tag22829" onclick="CopyToClipboard('tag22829');return false;" class="tag-decoration">testing-5.2.1</div><div id="tag26099" onclick="CopyToClipboard('tag26099');return false;" class="tag-decoration">testing-v5</div><div id="tag30635" onclick="CopyToClipboard('tag30635');return false;" class="tag-decoration">testing-v5.2</div><div id="tag7071" onclick="CopyToClipboard('tag7071');return false;" class="tag-decoration">testing-v5.2.1</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/61e412459a49ccdcecaec31296304c6914526dc2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52846792940" target="_blank">2026-12-30 21:48:12</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="sabnzbd" \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e WEBUI_PORTS="8080/tcp" \ #(3)!
        -e ARGS="" \
        -e TZ="Etc/UTC" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/sabnzbd
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      sabnzbd:
        container_name: sabnzbd
        image: ghcr.io/hotio/sabnzbd
        ports:
          - "8080:8080"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8080/tcp #(3)!
          - ARGS
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
