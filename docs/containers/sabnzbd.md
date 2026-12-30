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
<tr><td><div id="tag18530" onclick="CopyToClipboard('tag18530');return false;" class="tag-decoration">nightly</div><div id="tag12166" onclick="CopyToClipboard('tag12166');return false;" class="tag-decoration">nightly-e199a5a</div><div id="tag20633" onclick="CopyToClipboard('tag20633');return false;" class="tag-decoration">nightly-42e8aaca22d27afa5f722d2bc57916e93a824b7d</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/e199a5af706d1695942e0e01545e8db3229d4223" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52784155163" target="_blank">2026-12-30 15:46:17</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag7993" onclick="CopyToClipboard('tag7993');return false;" class="tag-decoration">release</div><div id="tag14379" onclick="CopyToClipboard('tag14379');return false;" class="tag-decoration">release-5a4a247</div><div id="tag28419" onclick="CopyToClipboard('tag28419');return false;" class="tag-decoration">release-5.2.1</div><div id="tag21386" onclick="CopyToClipboard('tag21386');return false;" class="tag-decoration">release-v5</div><div id="tag4964" onclick="CopyToClipboard('tag4964');return false;" class="tag-decoration">release-v5.2</div><div id="tag11816" onclick="CopyToClipboard('tag11816');return false;" class="tag-decoration">release-v5.2.1</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/5a4a247740fb15dccc573a801bd96495b35c787c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52784166205" target="_blank">2026-12-30 15:46:21</a></td></tr>
<tr><td><div id="tag3334" onclick="CopyToClipboard('tag3334');return false;" class="tag-decoration">testing</div><div id="tag7712" onclick="CopyToClipboard('tag7712');return false;" class="tag-decoration">testing-61e4124</div><div id="tag20286" onclick="CopyToClipboard('tag20286');return false;" class="tag-decoration">testing-5.2.1</div><div id="tag22686" onclick="CopyToClipboard('tag22686');return false;" class="tag-decoration">testing-v5</div><div id="tag7045" onclick="CopyToClipboard('tag7045');return false;" class="tag-decoration">testing-v5.2</div><div id="tag19174" onclick="CopyToClipboard('tag19174');return false;" class="tag-decoration">testing-v5.2.1</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/61e412459a49ccdcecaec31296304c6914526dc2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52846792940" target="_blank">2026-12-30 21:48:12</a></td></tr>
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
