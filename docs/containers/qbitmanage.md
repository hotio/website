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
<tr><td><div id="tag2700" onclick="CopyToClipboard('tag2700');return false;" class="tag-decoration">nightly</div><div id="tag4851" onclick="CopyToClipboard('tag4851');return false;" class="tag-decoration">nightly-6b4c557</div><div id="tag4660" onclick="CopyToClipboard('tag4660');return false;" class="tag-decoration">nightly-d7e4ac284e09ada9099f02e336e37d245334e2c3</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/qbitmanage/commit/6b4c5574b8acbc02c00b999cdfb929d2c4b988a2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/50371474285" target="_blank">2026-12-18 19:27:14</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag24676" onclick="CopyToClipboard('tag24676');return false;" class="tag-decoration">release</div><div id="tag6644" onclick="CopyToClipboard('tag6644');return false;" class="tag-decoration">release-84643a8</div><div id="tag12035" onclick="CopyToClipboard('tag12035');return false;" class="tag-decoration">release-5.0.0</div><div id="tag18644" onclick="CopyToClipboard('tag18644');return false;" class="tag-decoration">release-v5</div><div id="tag21355" onclick="CopyToClipboard('tag21355');return false;" class="tag-decoration">release-v5.0</div><div id="tag23578" onclick="CopyToClipboard('tag23578');return false;" class="tag-decoration">release-v5.0.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/qbitmanage/commit/84643a84caa734083d10d2c48a12581bfdac42cc" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/50371478057" target="_blank">2026-12-18 19:27:15</a></td></tr>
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
