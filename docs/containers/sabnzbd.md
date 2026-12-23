---
hide:
  - toc
title: hotio/sabnzbd
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/sabnzbd/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag30806" onclick="CopyToClipboard('tag30806');return false;" class="tag-decoration">nightly</div><div id="tag19451" onclick="CopyToClipboard('tag19451');return false;" class="tag-decoration">nightly-0178bd5</div><div id="tag2547" onclick="CopyToClipboard('tag2547');return false;" class="tag-decoration">nightly-b3f815a3441a1f5cb33a0bc3c1ec1adb269c610d</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/0178bd50649e7c89b5fe4771c418b1e1cb2ce62f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/51409404822" target="_blank">2026-12-23 18:40:25</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag31881" onclick="CopyToClipboard('tag31881');return false;" class="tag-decoration">release</div><div id="tag25880" onclick="CopyToClipboard('tag25880');return false;" class="tag-decoration">release-071ba06</div><div id="tag13759" onclick="CopyToClipboard('tag13759');return false;" class="tag-decoration">release-5.2.0</div><div id="tag28086" onclick="CopyToClipboard('tag28086');return false;" class="tag-decoration">release-v5</div><div id="tag23118" onclick="CopyToClipboard('tag23118');return false;" class="tag-decoration">release-v5.2</div><div id="tag5972" onclick="CopyToClipboard('tag5972');return false;" class="tag-decoration">release-v5.2.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/071ba06e5a61a20052043c95042caa85ef3d637e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/51409442206" target="_blank">2026-12-23 18:40:35</a></td></tr>
<tr><td><div id="tag4572" onclick="CopyToClipboard('tag4572');return false;" class="tag-decoration">testing</div><div id="tag25156" onclick="CopyToClipboard('tag25156');return false;" class="tag-decoration">testing-28417cd</div><div id="tag24677" onclick="CopyToClipboard('tag24677');return false;" class="tag-decoration">testing-5.2.1RC1</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/28417cd02738a504f8b8180d99b9a7527e323abc" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/50959083258" target="_blank">2026-12-22 03:00:16</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="sabnzbd" \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e WEBUI_PORTS="8080/tcp" \ #(3)!
        -e ARGS="" \
        -e TZ="Etc/UTC" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/sabnzbd
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      sabnzbd:
        container_name: sabnzbd
        image: ghcr.io/hotio/sabnzbd
        ports:
          - "8080:8080"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8080/tcp #(3)!
          - ARGS
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
