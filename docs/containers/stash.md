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
<tr><td><div id="tag1620" onclick="CopyToClipboard('tag1620');return false;" class="tag-decoration">nightly</div><div id="tag6466" onclick="CopyToClipboard('tag6466');return false;" class="tag-decoration">nightly-5ed55f4</div><div id="tag11701" onclick="CopyToClipboard('tag11701');return false;" class="tag-decoration">nightly-37a7fe7dbdf2be012c8682e1ad857ad1133e26dd</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/5ed55f49860146ed949a2fcaf27d058f56efabeb" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/51571081476" target="_blank">2026-12-24 11:01:30</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag22522" onclick="CopyToClipboard('tag22522');return false;" class="tag-decoration">release</div><div id="tag3166" onclick="CopyToClipboard('tag3166');return false;" class="tag-decoration">release-57c0294</div><div id="tag3138" onclick="CopyToClipboard('tag3138');return false;" class="tag-decoration">release-0.32.1</div><div id="tag16630" onclick="CopyToClipboard('tag16630');return false;" class="tag-decoration">release-v0</div><div id="tag9949" onclick="CopyToClipboard('tag9949');return false;" class="tag-decoration">release-v0.32</div><div id="tag17343" onclick="CopyToClipboard('tag17343');return false;" class="tag-decoration">release-v0.32.1</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/57c0294c3d800d6085b4915511e962d06a0cb90f" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/stash/actions/runs/51408005203" target="_blank">2026-12-23 18:33:31</a></td></tr>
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
