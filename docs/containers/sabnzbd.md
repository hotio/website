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
<tr><td><div id="tag2837" onclick="CopyToClipboard('tag2837');return false;" class="tag-decoration">nightly</div><div id="tag25419" onclick="CopyToClipboard('tag25419');return false;" class="tag-decoration">nightly-cce9dd5</div><div id="tag26323" onclick="CopyToClipboard('tag26323');return false;" class="tag-decoration">nightly-265e7cae21bcc845bbaf0b78b63ceb5a3daff638</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/cce9dd5034cb03c31d3a70108782b4ea78918eb4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/53058845669" target="_blank">2026-12-31 23:58:55</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag29473" onclick="CopyToClipboard('tag29473');return false;" class="tag-decoration">release</div><div id="tag15908" onclick="CopyToClipboard('tag15908');return false;" class="tag-decoration">release-73abc74</div><div id="tag10260" onclick="CopyToClipboard('tag10260');return false;" class="tag-decoration">release-5.2.1</div><div id="tag10754" onclick="CopyToClipboard('tag10754');return false;" class="tag-decoration">release-v5</div><div id="tag21081" onclick="CopyToClipboard('tag21081');return false;" class="tag-decoration">release-v5.2</div><div id="tag3284" onclick="CopyToClipboard('tag3284');return false;" class="tag-decoration">release-v5.2.1</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/73abc749cfae861d175ab838305eeb6cbd0fb184" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52846785384" target="_blank">2026-12-30 21:48:09</a></td></tr>
<tr><td><div id="tag8311" onclick="CopyToClipboard('tag8311');return false;" class="tag-decoration">testing</div><div id="tag28328" onclick="CopyToClipboard('tag28328');return false;" class="tag-decoration">testing-61e4124</div><div id="tag29937" onclick="CopyToClipboard('tag29937');return false;" class="tag-decoration">testing-5.2.1</div><div id="tag1881" onclick="CopyToClipboard('tag1881');return false;" class="tag-decoration">testing-v5</div><div id="tag4646" onclick="CopyToClipboard('tag4646');return false;" class="tag-decoration">testing-v5.2</div><div id="tag25260" onclick="CopyToClipboard('tag25260');return false;" class="tag-decoration">testing-v5.2.1</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/61e412459a49ccdcecaec31296304c6914526dc2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52846792940" target="_blank">2026-12-30 21:48:12</a></td></tr>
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
