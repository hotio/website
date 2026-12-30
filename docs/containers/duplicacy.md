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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag25163" onclick="CopyToClipboard('tag25163');return false;" class="tag-decoration">release</div><div id="tag24437" onclick="CopyToClipboard('tag24437');return false;" class="tag-decoration">release-111e2fa</div><div id="tag15330" onclick="CopyToClipboard('tag15330');return false;" class="tag-decoration">release-1.8.3</div><div id="tag5902" onclick="CopyToClipboard('tag5902');return false;" class="tag-decoration">release-v1</div><div id="tag10045" onclick="CopyToClipboard('tag10045');return false;" class="tag-decoration">release-v1.8</div><div id="tag22355" onclick="CopyToClipboard('tag22355');return false;" class="tag-decoration">release-v1.8.3</div></td><td>Stable</td><td><a href="https://github.com/hotio/duplicacy/commit/111e2fad48135d8c49d09f68d685344abc105012" target="_blank">Modified: meta.json, packages.txt</a></td><td><a href="https://github.com/hotio/duplicacy/actions/runs/52716232484" target="_blank">2026-12-30 08:56:27</a></td></tr>
<tr><td><div id="tag2870" onclick="CopyToClipboard('tag2870');return false;" class="tag-decoration">testing</div><div id="tag8982" onclick="CopyToClipboard('tag8982');return false;" class="tag-decoration">testing-0d6212b</div><div id="tag27284" onclick="CopyToClipboard('tag27284');return false;" class="tag-decoration">testing-1.8.3</div><div id="tag10061" onclick="CopyToClipboard('tag10061');return false;" class="tag-decoration">testing-v1</div><div id="tag21661" onclick="CopyToClipboard('tag21661');return false;" class="tag-decoration">testing-v1.8</div><div id="tag1111" onclick="CopyToClipboard('tag1111');return false;" class="tag-decoration">testing-v1.8.3</div></td><td>Latest</td><td><a href="https://github.com/hotio/duplicacy/commit/0d6212b2201fd9dec70f5e195c0bd425e95b1cd7" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/duplicacy/actions/runs/52854799504" target="_blank">2026-12-30 22:39:13</a></td></tr>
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
