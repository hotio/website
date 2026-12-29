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
<tr><td><div id="tag2644" onclick="CopyToClipboard('tag2644');return false;" class="tag-decoration">nightly</div><div id="tag2746" onclick="CopyToClipboard('tag2746');return false;" class="tag-decoration">nightly-736a87c</div><div id="tag20522" onclick="CopyToClipboard('tag20522');return false;" class="tag-decoration">nightly-5720c0cf5c1296f9a1acac111b176c31c6e825a0</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/736a87c6da0d8431ccda9857da12c198f63b5656" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/stash/actions/runs/52498176588" target="_blank">2026-12-29 10:10:29</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag16484" onclick="CopyToClipboard('tag16484');return false;" class="tag-decoration">release</div><div id="tag16448" onclick="CopyToClipboard('tag16448');return false;" class="tag-decoration">release-f3e20fe</div><div id="tag20727" onclick="CopyToClipboard('tag20727');return false;" class="tag-decoration">release-0.32.1</div><div id="tag23752" onclick="CopyToClipboard('tag23752');return false;" class="tag-decoration">release-v0</div><div id="tag685" onclick="CopyToClipboard('tag685');return false;" class="tag-decoration">release-v0.32</div><div id="tag5877" onclick="CopyToClipboard('tag5877');return false;" class="tag-decoration">release-v0.32.1</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/f3e20fe1c1a725fdcc1c3d59d6c9783f4754f0d4" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/stash/actions/runs/52498242044" target="_blank">2026-12-29 10:10:52</a></td></tr>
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
