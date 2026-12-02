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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag32287" onclick="CopyToClipboard('tag32287');return false;" class="tag-decoration">release</div><div id="tag18868" onclick="CopyToClipboard('tag18868');return false;" class="tag-decoration">release-487a779</div><div id="tag1467" onclick="CopyToClipboard('tag1467');return false;" class="tag-decoration">release-1.8.3</div><div id="tag7770" onclick="CopyToClipboard('tag7770');return false;" class="tag-decoration">release-v1</div><div id="tag16681" onclick="CopyToClipboard('tag16681');return false;" class="tag-decoration">release-v1.8</div><div id="tag26503" onclick="CopyToClipboard('tag26503');return false;" class="tag-decoration">release-v1.8.3</div></td><td>Stable</td><td><a href="https://github.com/hotio/duplicacy/commit/487a779c9a7b32c415f60e56aa1f5c96b4090be9" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/duplicacy/actions/runs/46090764843" target="_blank">2026-11-28 00:59:04</a></td></tr>
<tr><td><div id="tag15149" onclick="CopyToClipboard('tag15149');return false;" class="tag-decoration">testing</div><div id="tag19002" onclick="CopyToClipboard('tag19002');return false;" class="tag-decoration">testing-a471860</div><div id="tag12561" onclick="CopyToClipboard('tag12561');return false;" class="tag-decoration">testing-1.8.3</div><div id="tag31588" onclick="CopyToClipboard('tag31588');return false;" class="tag-decoration">testing-v1</div><div id="tag14204" onclick="CopyToClipboard('tag14204');return false;" class="tag-decoration">testing-v1.8</div><div id="tag15166" onclick="CopyToClipboard('tag15166');return false;" class="tag-decoration">testing-v1.8.3</div></td><td>Latest</td><td><a href="https://github.com/hotio/duplicacy/commit/a471860e918318c3272b1fee94f87f8a7ea22ac2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/duplicacy/actions/runs/46783678881" target="_blank">2026-12-02 01:00:28</a></td></tr>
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
