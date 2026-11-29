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
<tr><td><div id="tag32113" onclick="CopyToClipboard('tag32113');return false;" class="tag-decoration">nightly</div><div id="tag17325" onclick="CopyToClipboard('tag17325');return false;" class="tag-decoration">nightly-78791b7</div><div id="tag19345" onclick="CopyToClipboard('tag19345');return false;" class="tag-decoration">nightly-049e1f413c551241a49320bb2cbee348756616df</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/qbitmanage/commit/78791b7c7702794684a3715ec3dca978a38cda37" target="_blank">update test url</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/46257323595" target="_blank">2026-11-29 11:27:19</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag28298" onclick="CopyToClipboard('tag28298');return false;" class="tag-decoration">release</div><div id="tag21831" onclick="CopyToClipboard('tag21831');return false;" class="tag-decoration">release-572b8c0</div><div id="tag26559" onclick="CopyToClipboard('tag26559');return false;" class="tag-decoration">release-5.0.0</div><div id="tag12750" onclick="CopyToClipboard('tag12750');return false;" class="tag-decoration">release-v5</div><div id="tag27909" onclick="CopyToClipboard('tag27909');return false;" class="tag-decoration">release-v5.0</div><div id="tag13782" onclick="CopyToClipboard('tag13782');return false;" class="tag-decoration">release-v5.0.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/qbitmanage/commit/572b8c04103eb2deed529ad4d9611f995b782d35" target="_blank">update test url</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/46257288680" target="_blank">2026-11-29 11:26:53</a></td></tr>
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
