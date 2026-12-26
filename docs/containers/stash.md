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
<tr><td><div id="tag6826" onclick="CopyToClipboard('tag6826');return false;" class="tag-decoration">nightly</div><div id="tag10226" onclick="CopyToClipboard('tag10226');return false;" class="tag-decoration">nightly-27f41ba</div><div id="tag21089" onclick="CopyToClipboard('tag21089');return false;" class="tag-decoration">nightly-5720c0cf5c1296f9a1acac111b176c31c6e825a0</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/27f41bad572986ac603ee5c7663c540bc235c5fa" target="_blank">update to Ubuntu 26.04</a></td><td><a href="https://github.com/hotio/stash/actions/runs/51904870762" target="_blank">2026-12-26 05:46:10</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag22947" onclick="CopyToClipboard('tag22947');return false;" class="tag-decoration">release</div><div id="tag427" onclick="CopyToClipboard('tag427');return false;" class="tag-decoration">release-8f3756c</div><div id="tag15153" onclick="CopyToClipboard('tag15153');return false;" class="tag-decoration">release-0.32.1</div><div id="tag32246" onclick="CopyToClipboard('tag32246');return false;" class="tag-decoration">release-v0</div><div id="tag2170" onclick="CopyToClipboard('tag2170');return false;" class="tag-decoration">release-v0.32</div><div id="tag3448" onclick="CopyToClipboard('tag3448');return false;" class="tag-decoration">release-v0.32.1</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/8f3756cf31302ce832e5b7803ce70cfb355a63e0" target="_blank">update to Ubuntu 26.04</a></td><td><a href="https://github.com/hotio/stash/actions/runs/51905043539" target="_blank">2026-12-26 05:47:53</a></td></tr>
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
