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
<tr><td><div id="tag22322" onclick="CopyToClipboard('tag22322');return false;" class="tag-decoration">nightly</div><div id="tag8573" onclick="CopyToClipboard('tag8573');return false;" class="tag-decoration">nightly-9720a61</div><div id="tag26634" onclick="CopyToClipboard('tag26634');return false;" class="tag-decoration">nightly-f76747a6bd5d0abdaa3d4a070e3e2db69fa63a5d</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/9720a6197ffb7e397c870675a52b5b52a0c82761" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/53125344717" target="_blank">2027-01-01 10:25:06</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag9961" onclick="CopyToClipboard('tag9961');return false;" class="tag-decoration">release</div><div id="tag15808" onclick="CopyToClipboard('tag15808');return false;" class="tag-decoration">release-55d245a</div><div id="tag592" onclick="CopyToClipboard('tag592');return false;" class="tag-decoration">release-0.32.1</div><div id="tag9436" onclick="CopyToClipboard('tag9436');return false;" class="tag-decoration">release-v0</div><div id="tag5270" onclick="CopyToClipboard('tag5270');return false;" class="tag-decoration">release-v0.32</div><div id="tag19572" onclick="CopyToClipboard('tag19572');return false;" class="tag-decoration">release-v0.32.1</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/55d245ae6dc783feee2578d80d9d6c86e3a7f06b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/53125344305" target="_blank">2027-01-01 10:25:06</a></td></tr>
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
