---
hide:
  - toc
title: hotio/duplicacy
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/duplicacy){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/duplicacy){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://duplicacy.com){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag32564" onclick="CopyToClipboard('tag32564');return false;" class="tag-decoration">release</div><div id="tag22430" onclick="CopyToClipboard('tag22430');return false;" class="tag-decoration">release-21523c0</div><div id="tag30614" onclick="CopyToClipboard('tag30614');return false;" class="tag-decoration">release-1.8.3</div><div id="tag4874" onclick="CopyToClipboard('tag4874');return false;" class="tag-decoration">release-v1</div><div id="tag7742" onclick="CopyToClipboard('tag7742');return false;" class="tag-decoration">release-v1.8</div><div id="tag30163" onclick="CopyToClipboard('tag30163');return false;" class="tag-decoration">release-v1.8.3</div></td><td>Stable</td><td><a href="https://github.com/hotio/duplicacy/commit/21523c0a830718c1b95e1d968bbc5b627d160a02" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/duplicacy/actions/runs/50189508920" target="_blank">2026-12-18 00:08:08</a></td></tr>
<tr><td><div id="tag11842" onclick="CopyToClipboard('tag11842');return false;" class="tag-decoration">testing</div><div id="tag5605" onclick="CopyToClipboard('tag5605');return false;" class="tag-decoration">testing-24e6fb3</div><div id="tag2582" onclick="CopyToClipboard('tag2582');return false;" class="tag-decoration">testing-1.8.3</div><div id="tag9239" onclick="CopyToClipboard('tag9239');return false;" class="tag-decoration">testing-v1</div><div id="tag25683" onclick="CopyToClipboard('tag25683');return false;" class="tag-decoration">testing-v1.8</div><div id="tag19314" onclick="CopyToClipboard('tag19314');return false;" class="tag-decoration">testing-v1.8.3</div></td><td>Latest</td><td><a href="https://github.com/hotio/duplicacy/commit/24e6fb34c7976e377fe0573d69ec80999a0d3d36" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/duplicacy/actions/runs/49963620782" target="_blank">2026-12-17 02:57:49</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="duplicacy" \
        --hostname="duplicacy" \
        -p 3875:3875 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="3875/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_cache>:/cache \
        -v /<host_folder_logs>:/logs \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/duplicacy
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      duplicacy:
        container_name: duplicacy
        hostname: duplicacy
        image: ghcr.io/hotio/duplicacy
        ports:
          - "3875:3875"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=3875/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_cache>:/cache
          - /<host_folder_logs>:/logs
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

If you don't want to enter your password every time you restart the container, you can set the environment variable `DWE_PASSWORD` with your password or starting with version 1.4.1 a file `/config/keyring` will be created that stores your password encryted if you click the checkmark on the login page.

--8<-- "includes/wireguard.md"
