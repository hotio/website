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
<tr><td><div id="tag32523" onclick="CopyToClipboard('tag32523');return false;" class="tag-decoration">nightly</div><div id="tag25576" onclick="CopyToClipboard('tag25576');return false;" class="tag-decoration">nightly-2aa7c8c</div><div id="tag6937" onclick="CopyToClipboard('tag6937');return false;" class="tag-decoration">nightly-85409cb30d708bd3c68adab6423082f36d9d0a6f</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/2aa7c8c41554770c6a5dcc312abf6510f84d8ab6" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52884077344" target="_blank">2026-12-31 02:09:20</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag4395" onclick="CopyToClipboard('tag4395');return false;" class="tag-decoration">release</div><div id="tag8780" onclick="CopyToClipboard('tag8780');return false;" class="tag-decoration">release-73abc74</div><div id="tag12544" onclick="CopyToClipboard('tag12544');return false;" class="tag-decoration">release-5.2.1</div><div id="tag31264" onclick="CopyToClipboard('tag31264');return false;" class="tag-decoration">release-v5</div><div id="tag17241" onclick="CopyToClipboard('tag17241');return false;" class="tag-decoration">release-v5.2</div><div id="tag28971" onclick="CopyToClipboard('tag28971');return false;" class="tag-decoration">release-v5.2.1</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/73abc749cfae861d175ab838305eeb6cbd0fb184" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52846785384" target="_blank">2026-12-30 21:48:09</a></td></tr>
<tr><td><div id="tag14308" onclick="CopyToClipboard('tag14308');return false;" class="tag-decoration">testing</div><div id="tag25041" onclick="CopyToClipboard('tag25041');return false;" class="tag-decoration">testing-61e4124</div><div id="tag12518" onclick="CopyToClipboard('tag12518');return false;" class="tag-decoration">testing-5.2.1</div><div id="tag10333" onclick="CopyToClipboard('tag10333');return false;" class="tag-decoration">testing-v5</div><div id="tag26304" onclick="CopyToClipboard('tag26304');return false;" class="tag-decoration">testing-v5.2</div><div id="tag29575" onclick="CopyToClipboard('tag29575');return false;" class="tag-decoration">testing-v5.2.1</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/61e412459a49ccdcecaec31296304c6914526dc2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52846792940" target="_blank">2026-12-30 21:48:12</a></td></tr>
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
