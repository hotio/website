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
<tr><td><div id="tag30364" onclick="CopyToClipboard('tag30364');return false;" class="tag-decoration">nightly</div><div id="tag6719" onclick="CopyToClipboard('tag6719');return false;" class="tag-decoration">nightly-213634b</div><div id="tag10368" onclick="CopyToClipboard('tag10368');return false;" class="tag-decoration">nightly-8777c0beed0605b4620341fb9de9a6467132f1b3</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/213634b2b36c297b15ebd50ffdf0c54d09d7ff0e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/49013617733" target="_blank">2026-12-12 19:02:06</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag22651" onclick="CopyToClipboard('tag22651');return false;" class="tag-decoration">release</div><div id="tag15313" onclick="CopyToClipboard('tag15313');return false;" class="tag-decoration">release-6ff52a0</div><div id="tag24429" onclick="CopyToClipboard('tag24429');return false;" class="tag-decoration">release-0.32.0</div><div id="tag6061" onclick="CopyToClipboard('tag6061');return false;" class="tag-decoration">release-v0</div><div id="tag6022" onclick="CopyToClipboard('tag6022');return false;" class="tag-decoration">release-v0.32</div><div id="tag15709" onclick="CopyToClipboard('tag15709');return false;" class="tag-decoration">release-v0.32.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/6ff52a0247a682f7d7c7213119f4f8d7e49d6609" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/49013621861" target="_blank">2026-12-12 19:02:09</a></td></tr>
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
