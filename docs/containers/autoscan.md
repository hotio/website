---
hide:
  - toc
title: hotio/autoscan
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/autoscan){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/autoscan){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/cloudbox/autoscan){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag29141" onclick="CopyToClipboard('tag29141');return false;" class="tag-decoration">nightly</div><div id="tag4632" onclick="CopyToClipboard('tag4632');return false;" class="tag-decoration">nightly-4ca126f</div><div id="tag5299" onclick="CopyToClipboard('tag5299');return false;" class="tag-decoration">nightly-1d41f4b47ede7531ecc24944bfcaf88db10c2ba7</div></td><td>Every commit to master</td><td><a href="https://github.com/hotio/autoscan/commit/4ca126f58946b5c16072c2bd6ccd952ae5d9112c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/autoscan/actions/runs/52704937438" target="_blank">2026-12-30 07:40:27</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag16242" onclick="CopyToClipboard('tag16242');return false;" class="tag-decoration">release</div><div id="tag8942" onclick="CopyToClipboard('tag8942');return false;" class="tag-decoration">release-cb602d4</div><div id="tag24837" onclick="CopyToClipboard('tag24837');return false;" class="tag-decoration">release-1.4.0</div><div id="tag23577" onclick="CopyToClipboard('tag23577');return false;" class="tag-decoration">release-v1</div><div id="tag31946" onclick="CopyToClipboard('tag31946');return false;" class="tag-decoration">release-v1.4</div><div id="tag30678" onclick="CopyToClipboard('tag30678');return false;" class="tag-decoration">release-v1.4.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/autoscan/commit/cb602d4d73a673713af3fcb71983e087d1b5826f" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/autoscan/actions/runs/51982346269" target="_blank">2026-12-26 17:25:53</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="autoscan" \
        -p 3030:3030 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="3030/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/autoscan
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      autoscan:
        container_name: autoscan
        image: ghcr.io/hotio/autoscan
        ports:
          - "3030:3030"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=3030/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
