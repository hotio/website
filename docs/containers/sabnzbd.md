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
<tr><td><div id="tag28957" onclick="CopyToClipboard('tag28957');return false;" class="tag-decoration">nightly</div><div id="tag23942" onclick="CopyToClipboard('tag23942');return false;" class="tag-decoration">nightly-e199a5a</div><div id="tag30438" onclick="CopyToClipboard('tag30438');return false;" class="tag-decoration">nightly-42e8aaca22d27afa5f722d2bc57916e93a824b7d</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/e199a5af706d1695942e0e01545e8db3229d4223" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52784155163" target="_blank">2026-12-30 15:46:17</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag8391" onclick="CopyToClipboard('tag8391');return false;" class="tag-decoration">release</div><div id="tag22396" onclick="CopyToClipboard('tag22396');return false;" class="tag-decoration">release-569c084</div><div id="tag23056" onclick="CopyToClipboard('tag23056');return false;" class="tag-decoration">release-5.2.0</div><div id="tag26182" onclick="CopyToClipboard('tag26182');return false;" class="tag-decoration">release-v5</div><div id="tag19132" onclick="CopyToClipboard('tag19132');return false;" class="tag-decoration">release-v5.2</div><div id="tag12919" onclick="CopyToClipboard('tag12919');return false;" class="tag-decoration">release-v5.2.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/569c08463c3cc4c774400887eaff904e7c0b59dc" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52704500661" target="_blank">2026-12-30 07:37:16</a></td></tr>
<tr><td><div id="tag8595" onclick="CopyToClipboard('tag8595');return false;" class="tag-decoration">testing</div><div id="tag6747" onclick="CopyToClipboard('tag6747');return false;" class="tag-decoration">testing-c0af72a</div><div id="tag19699" onclick="CopyToClipboard('tag19699');return false;" class="tag-decoration">testing-5.2.1RC2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/c0af72aab3b499cded1cf8fca1d85f961aee1dfd" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52704501779" target="_blank">2026-12-30 07:37:16</a></td></tr>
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
