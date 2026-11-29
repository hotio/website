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
<tr><td><div id="tag9269" onclick="CopyToClipboard('tag9269');return false;" class="tag-decoration">nightly</div><div id="tag32349" onclick="CopyToClipboard('tag32349');return false;" class="tag-decoration">nightly-e194364</div><div id="tag25849" onclick="CopyToClipboard('tag25849');return false;" class="tag-decoration">nightly-12290938198e3a63c4578f68a3e8cb08632fbb36</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/e194364d945e42fa5fd02f83caf50131c25e8c54" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/46302032815" target="_blank">2026-11-29 19:38:31</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag14788" onclick="CopyToClipboard('tag14788');return false;" class="tag-decoration">release</div><div id="tag13651" onclick="CopyToClipboard('tag13651');return false;" class="tag-decoration">release-14448d6</div><div id="tag15474" onclick="CopyToClipboard('tag15474');return false;" class="tag-decoration">release-0.32.0</div><div id="tag468" onclick="CopyToClipboard('tag468');return false;" class="tag-decoration">release-v0</div><div id="tag13310" onclick="CopyToClipboard('tag13310');return false;" class="tag-decoration">release-v0.32</div><div id="tag24368" onclick="CopyToClipboard('tag24368');return false;" class="tag-decoration">release-v0.32.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/14448d654fb2c9553518465d5db3414b33b5e97c" target="_blank">Modified: meta.json, packages.txt</a></td><td><a href="https://github.com/hotio/stash/actions/runs/45827804931" target="_blank">2026-11-26 13:18:01</a></td></tr>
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
