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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag6328" onclick="CopyToClipboard('tag6328');return false;" class="tag-decoration">release</div><div id="tag29450" onclick="CopyToClipboard('tag29450');return false;" class="tag-decoration">release-dc0de5f</div><div id="tag29827" onclick="CopyToClipboard('tag29827');return false;" class="tag-decoration">release-1.8.3</div><div id="tag11373" onclick="CopyToClipboard('tag11373');return false;" class="tag-decoration">release-v1</div><div id="tag6014" onclick="CopyToClipboard('tag6014');return false;" class="tag-decoration">release-v1.8</div><div id="tag2360" onclick="CopyToClipboard('tag2360');return false;" class="tag-decoration">release-v1.8.3</div></td><td>Stable</td><td><a href="https://github.com/hotio/duplicacy/commit/dc0de5f91cf86c1f6c3caad4b9dad7aa624fb2ad" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/duplicacy/actions/runs/49475721032" target="_blank">2026-12-15 06:01:14</a></td></tr>
<tr><td><div id="tag24269" onclick="CopyToClipboard('tag24269');return false;" class="tag-decoration">testing</div><div id="tag20988" onclick="CopyToClipboard('tag20988');return false;" class="tag-decoration">testing-8328df5</div><div id="tag8227" onclick="CopyToClipboard('tag8227');return false;" class="tag-decoration">testing-1.8.3</div><div id="tag3864" onclick="CopyToClipboard('tag3864');return false;" class="tag-decoration">testing-v1</div><div id="tag2319" onclick="CopyToClipboard('tag2319');return false;" class="tag-decoration">testing-v1.8</div><div id="tag17719" onclick="CopyToClipboard('tag17719');return false;" class="tag-decoration">testing-v1.8.3</div></td><td>Latest</td><td><a href="https://github.com/hotio/duplicacy/commit/8328df5472ff93d78eb56c0e8bd0b930fea42c89" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/duplicacy/actions/runs/49915562595" target="_blank">2026-12-16 22:00:25</a></td></tr>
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
