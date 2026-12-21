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
<tr><td><div id="tag27667" onclick="CopyToClipboard('tag27667');return false;" class="tag-decoration">nightly</div><div id="tag19434" onclick="CopyToClipboard('tag19434');return false;" class="tag-decoration">nightly-52c9987</div><div id="tag27927" onclick="CopyToClipboard('tag27927');return false;" class="tag-decoration">nightly-1f8b89651abfbba38cd8ac304a551640887a1286</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/52c99874bac5494a6dd956fab76444567a9bd2eb" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/50290814899" target="_blank">2026-12-18 12:00:17</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag29121" onclick="CopyToClipboard('tag29121');return false;" class="tag-decoration">release</div><div id="tag25885" onclick="CopyToClipboard('tag25885');return false;" class="tag-decoration">release-1f91baf</div><div id="tag30825" onclick="CopyToClipboard('tag30825');return false;" class="tag-decoration">release-0.32.1</div><div id="tag27193" onclick="CopyToClipboard('tag27193');return false;" class="tag-decoration">release-v0</div><div id="tag20005" onclick="CopyToClipboard('tag20005');return false;" class="tag-decoration">release-v0.32</div><div id="tag25263" onclick="CopyToClipboard('tag25263');return false;" class="tag-decoration">release-v0.32.1</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/1f91baf62d0cc928cbbd2d6b4b04722e946941f0" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/50923912559" target="_blank">2026-12-21 23:20:11</a></td></tr>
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
