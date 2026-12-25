---
hide:
  - toc
title: hotio/qbitmanage
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/qbitmanage){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/qbitmanage){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/StuffAnThings/qbit_manage){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag18696" onclick="CopyToClipboard('tag18696');return false;" class="tag-decoration">nightly</div><div id="tag704" onclick="CopyToClipboard('tag704');return false;" class="tag-decoration">nightly-eb4009d</div><div id="tag4137" onclick="CopyToClipboard('tag4137');return false;" class="tag-decoration">nightly-d4db2365fd4b8a1a6a10effec4dcf47fc2a0bd5e</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/qbitmanage/commit/eb4009d7413615377bc8fc79753efca543759cfa" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/51765478878" target="_blank">2026-12-25 09:47:36</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag15710" onclick="CopyToClipboard('tag15710');return false;" class="tag-decoration">release</div><div id="tag16710" onclick="CopyToClipboard('tag16710');return false;" class="tag-decoration">release-fa32806</div><div id="tag19289" onclick="CopyToClipboard('tag19289');return false;" class="tag-decoration">release-5.0.0</div><div id="tag19417" onclick="CopyToClipboard('tag19417');return false;" class="tag-decoration">release-v5</div><div id="tag1293" onclick="CopyToClipboard('tag1293');return false;" class="tag-decoration">release-v5.0</div><div id="tag21437" onclick="CopyToClipboard('tag21437');return false;" class="tag-decoration">release-v5.0.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/qbitmanage/commit/fa32806de3852834a4ace8bcf540f98de890a188" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/51378826393" target="_blank">2026-12-23 16:14:05</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="qbitmanage" \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="8080/tcp" \ #(3)!
        -e ARGS="" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/qbitmanage
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      qbitmanage:
        container_name: qbitmanage
        image: ghcr.io/hotio/qbitmanage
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
