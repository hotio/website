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
<tr><td><div id="tag15717" onclick="CopyToClipboard('tag15717');return false;" class="tag-decoration">nightly</div><div id="tag21627" onclick="CopyToClipboard('tag21627');return false;" class="tag-decoration">nightly-4cdf105</div><div id="tag11562" onclick="CopyToClipboard('tag11562');return false;" class="tag-decoration">nightly-6a55142d1d477b4d1af5f3d239afd3015b5d1b4d</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/4cdf10541379bb190a2e9b256eedc9b1b5bd20f7" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/47297720408" target="_blank">2026-12-04 08:27:35</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag20329" onclick="CopyToClipboard('tag20329');return false;" class="tag-decoration">release</div><div id="tag7009" onclick="CopyToClipboard('tag7009');return false;" class="tag-decoration">release-56f037d</div><div id="tag20453" onclick="CopyToClipboard('tag20453');return false;" class="tag-decoration">release-0.32.0</div><div id="tag32382" onclick="CopyToClipboard('tag32382');return false;" class="tag-decoration">release-v0</div><div id="tag30041" onclick="CopyToClipboard('tag30041');return false;" class="tag-decoration">release-v0.32</div><div id="tag16850" onclick="CopyToClipboard('tag16850');return false;" class="tag-decoration">release-v0.32.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/56f037d2b8e5b938f67f5ea968007a28519b5be6" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/47297731488" target="_blank">2026-12-04 08:27:40</a></td></tr>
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
