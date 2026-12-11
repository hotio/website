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
<tr><td><div id="tag11251" onclick="CopyToClipboard('tag11251');return false;" class="tag-decoration">nightly</div><div id="tag11656" onclick="CopyToClipboard('tag11656');return false;" class="tag-decoration">nightly-f629134</div><div id="tag1528" onclick="CopyToClipboard('tag1528');return false;" class="tag-decoration">nightly-01dd18a58bd5c09d0764fed67d2fdb6ad2610d0e</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/qbitmanage/commit/f6291344974dbdfc5be5117012d0f12aa4b9304e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/48772199592" target="_blank">2026-12-11 11:20:46</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag6709" onclick="CopyToClipboard('tag6709');return false;" class="tag-decoration">release</div><div id="tag11983" onclick="CopyToClipboard('tag11983');return false;" class="tag-decoration">release-d1dff07</div><div id="tag19011" onclick="CopyToClipboard('tag19011');return false;" class="tag-decoration">release-5.0.0</div><div id="tag27837" onclick="CopyToClipboard('tag27837');return false;" class="tag-decoration">release-v5</div><div id="tag31169" onclick="CopyToClipboard('tag31169');return false;" class="tag-decoration">release-v5.0</div><div id="tag5454" onclick="CopyToClipboard('tag5454');return false;" class="tag-decoration">release-v5.0.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/qbitmanage/commit/d1dff07187f0344e9cd0c1a6098d8fc431a8457a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/48319799259" target="_blank">2026-12-09 14:06:05</a></td></tr>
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
