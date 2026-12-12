---
hide:
  - toc
title: hotio/bazarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/bazarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/bazarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/morpheus65535/bazarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag4934" onclick="CopyToClipboard('tag4934');return false;" class="tag-decoration">nightly</div><div id="tag14049" onclick="CopyToClipboard('tag14049');return false;" class="tag-decoration">nightly-6dfdc31</div><div id="tag5697" onclick="CopyToClipboard('tag5697');return false;" class="tag-decoration">nightly-1.6.3-beta.54</div><div id="tag26481" onclick="CopyToClipboard('tag26481');return false;" class="tag-decoration">nightly-v1</div><div id="tag25149" onclick="CopyToClipboard('tag25149');return false;" class="tag-decoration">nightly-v1.6</div><div id="tag3274" onclick="CopyToClipboard('tag3274');return false;" class="tag-decoration">nightly-v1.6.3</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/bazarr/commit/6dfdc31a0dd281390988cfba8493ffb94c49fb6d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/48946923745" target="_blank">2026-12-12 07:26:17</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag5696" onclick="CopyToClipboard('tag5696');return false;" class="tag-decoration">release</div><div id="tag24450" onclick="CopyToClipboard('tag24450');return false;" class="tag-decoration">release-fd9c90d</div><div id="tag13166" onclick="CopyToClipboard('tag13166');return false;" class="tag-decoration">release-1.6.2</div><div id="tag18080" onclick="CopyToClipboard('tag18080');return false;" class="tag-decoration">release-v1</div><div id="tag22396" onclick="CopyToClipboard('tag22396');return false;" class="tag-decoration">release-v1.6</div><div id="tag6782" onclick="CopyToClipboard('tag6782');return false;" class="tag-decoration">release-v1.6.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/bazarr/commit/fd9c90dd44b973380cf3abbf3c6587bb011501ae" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/48798832459" target="_blank">2026-12-11 14:06:35</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="bazarr" \
        -p 6767:6767 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="6767/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/bazarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      bazarr:
        container_name: bazarr
        image: ghcr.io/hotio/bazarr
        ports:
          - "6767:6767"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=6767/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
