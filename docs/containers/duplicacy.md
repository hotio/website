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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag849" onclick="CopyToClipboard('tag849');return false;" class="tag-decoration">release</div><div id="tag18391" onclick="CopyToClipboard('tag18391');return false;" class="tag-decoration">release-e382985</div><div id="tag20717" onclick="CopyToClipboard('tag20717');return false;" class="tag-decoration">release-1.8.3</div><div id="tag14096" onclick="CopyToClipboard('tag14096');return false;" class="tag-decoration">release-v1</div><div id="tag16350" onclick="CopyToClipboard('tag16350');return false;" class="tag-decoration">release-v1.8</div><div id="tag16672" onclick="CopyToClipboard('tag16672');return false;" class="tag-decoration">release-v1.8.3</div></td><td>Stable</td><td><a href="https://github.com/hotio/duplicacy/commit/e382985f5c786efb3544cce8a257ad0eb8642e38" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/duplicacy/actions/runs/50362079648" target="_blank">2026-12-18 18:35:18</a></td></tr>
<tr><td><div id="tag23881" onclick="CopyToClipboard('tag23881');return false;" class="tag-decoration">testing</div><div id="tag27126" onclick="CopyToClipboard('tag27126');return false;" class="tag-decoration">testing-f630a81</div><div id="tag25966" onclick="CopyToClipboard('tag25966');return false;" class="tag-decoration">testing-1.8.3</div><div id="tag29331" onclick="CopyToClipboard('tag29331');return false;" class="tag-decoration">testing-v1</div><div id="tag22502" onclick="CopyToClipboard('tag22502');return false;" class="tag-decoration">testing-v1.8</div><div id="tag16648" onclick="CopyToClipboard('tag16648');return false;" class="tag-decoration">testing-v1.8.3</div></td><td>Latest</td><td><a href="https://github.com/hotio/duplicacy/commit/f630a815b1629515083b41ffe3b19724f1bb64cf" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/duplicacy/actions/runs/50362107679" target="_blank">2026-12-18 18:35:27</a></td></tr>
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
