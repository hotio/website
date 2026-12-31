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
<tr><td><div id="tag10337" onclick="CopyToClipboard('tag10337');return false;" class="tag-decoration">nightly</div><div id="tag306" onclick="CopyToClipboard('tag306');return false;" class="tag-decoration">nightly-c912a25</div><div id="tag4784" onclick="CopyToClipboard('tag4784');return false;" class="tag-decoration">nightly-f76747a6bd5d0abdaa3d4a070e3e2db69fa63a5d</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/c912a2577c4439ba3d575fb2e87298cf1ec97682" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/52873702676" target="_blank">2026-12-31 00:50:07</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag2366" onclick="CopyToClipboard('tag2366');return false;" class="tag-decoration">release</div><div id="tag28169" onclick="CopyToClipboard('tag28169');return false;" class="tag-decoration">release-15afea9</div><div id="tag7174" onclick="CopyToClipboard('tag7174');return false;" class="tag-decoration">release-0.32.1</div><div id="tag23912" onclick="CopyToClipboard('tag23912');return false;" class="tag-decoration">release-v0</div><div id="tag1631" onclick="CopyToClipboard('tag1631');return false;" class="tag-decoration">release-v0.32</div><div id="tag8159" onclick="CopyToClipboard('tag8159');return false;" class="tag-decoration">release-v0.32.1</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/15afea919d5c94727199b102e7ad7672ffd40daa" target="_blank">Modified: meta.json, packages.txt</a></td><td><a href="https://github.com/hotio/stash/actions/runs/52641583269" target="_blank">2026-12-29 23:59:21</a></td></tr>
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
