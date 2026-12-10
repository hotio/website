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
<tr><td><div id="tag11335" onclick="CopyToClipboard('tag11335');return false;" class="tag-decoration">nightly</div><div id="tag17368" onclick="CopyToClipboard('tag17368');return false;" class="tag-decoration">nightly-6a830f0</div><div id="tag24962" onclick="CopyToClipboard('tag24962');return false;" class="tag-decoration">nightly-8777c0beed0605b4620341fb9de9a6467132f1b3</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/6a830f03558ccd5135e0172bff9fd02ee75171f2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/48639422103" target="_blank">2026-12-10 20:23:43</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag21350" onclick="CopyToClipboard('tag21350');return false;" class="tag-decoration">release</div><div id="tag17053" onclick="CopyToClipboard('tag17053');return false;" class="tag-decoration">release-dec1c3d</div><div id="tag25788" onclick="CopyToClipboard('tag25788');return false;" class="tag-decoration">release-0.32.0</div><div id="tag2930" onclick="CopyToClipboard('tag2930');return false;" class="tag-decoration">release-v0</div><div id="tag6970" onclick="CopyToClipboard('tag6970');return false;" class="tag-decoration">release-v0.32</div><div id="tag7792" onclick="CopyToClipboard('tag7792');return false;" class="tag-decoration">release-v0.32.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/dec1c3d91e75d6c64efbe7ebdc5d4d8398ead9b7" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/48639436277" target="_blank">2026-12-10 20:23:46</a></td></tr>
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
