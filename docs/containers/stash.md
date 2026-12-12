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
<tr><td><div id="tag19089" onclick="CopyToClipboard('tag19089');return false;" class="tag-decoration">nightly</div><div id="tag28977" onclick="CopyToClipboard('tag28977');return false;" class="tag-decoration">nightly-4434656</div><div id="tag25435" onclick="CopyToClipboard('tag25435');return false;" class="tag-decoration">nightly-8777c0beed0605b4620341fb9de9a6467132f1b3</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/443465617ae55edc7165db9b9e0de3cd15f590c0" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/stash/actions/runs/48927260663" target="_blank">2026-12-12 03:49:20</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag23129" onclick="CopyToClipboard('tag23129');return false;" class="tag-decoration">release</div><div id="tag2761" onclick="CopyToClipboard('tag2761');return false;" class="tag-decoration">release-37d467c</div><div id="tag24597" onclick="CopyToClipboard('tag24597');return false;" class="tag-decoration">release-0.32.0</div><div id="tag18384" onclick="CopyToClipboard('tag18384');return false;" class="tag-decoration">release-v0</div><div id="tag11121" onclick="CopyToClipboard('tag11121');return false;" class="tag-decoration">release-v0.32</div><div id="tag27845" onclick="CopyToClipboard('tag27845');return false;" class="tag-decoration">release-v0.32.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/37d467cb608aec2fdadf4d8126552b7671f93614" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/stash/actions/runs/48927244626" target="_blank">2026-12-12 03:49:08</a></td></tr>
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
