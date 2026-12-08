---
hide:
  - toc
title: hotio/stash
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/stash){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/stash){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/stashapp/stash){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag29138" onclick="CopyToClipboard('tag29138');return false;" class="tag-decoration">nightly</div><div id="tag9042" onclick="CopyToClipboard('tag9042');return false;" class="tag-decoration">nightly-0691144</div><div id="tag2876" onclick="CopyToClipboard('tag2876');return false;" class="tag-decoration">nightly-8777c0beed0605b4620341fb9de9a6467132f1b3</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/06911440bfedb6f830370fef971b3ca779c82af5" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/48087965837" target="_blank">2026-12-08 14:59:14</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag9204" onclick="CopyToClipboard('tag9204');return false;" class="tag-decoration">release</div><div id="tag26114" onclick="CopyToClipboard('tag26114');return false;" class="tag-decoration">release-95c94dd</div><div id="tag7385" onclick="CopyToClipboard('tag7385');return false;" class="tag-decoration">release-0.32.0</div><div id="tag29773" onclick="CopyToClipboard('tag29773');return false;" class="tag-decoration">release-v0</div><div id="tag11523" onclick="CopyToClipboard('tag11523');return false;" class="tag-decoration">release-v0.32</div><div id="tag22954" onclick="CopyToClipboard('tag22954');return false;" class="tag-decoration">release-v0.32.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/95c94ddf342996f63de25f7ef9fc83c71bef07bb" target="_blank">Modified: meta.json, packages.txt</a></td><td><a href="https://github.com/hotio/stash/actions/runs/47982201975" target="_blank">2026-12-08 03:52:34</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="stash" \
        -p 9999:9999 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9999/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/stash
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      stash:
        container_name: stash
        image: ghcr.io/hotio/stash
        ports:
          - "9999:9999"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9999/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
