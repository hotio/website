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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag4941" onclick="CopyToClipboard('tag4941');return false;" class="tag-decoration">release</div><div id="tag19563" onclick="CopyToClipboard('tag19563');return false;" class="tag-decoration">release-df8ab1b</div><div id="tag21424" onclick="CopyToClipboard('tag21424');return false;" class="tag-decoration">release-1.8.3</div><div id="tag32068" onclick="CopyToClipboard('tag32068');return false;" class="tag-decoration">release-v1</div><div id="tag24247" onclick="CopyToClipboard('tag24247');return false;" class="tag-decoration">release-v1.8</div><div id="tag5137" onclick="CopyToClipboard('tag5137');return false;" class="tag-decoration">release-v1.8.3</div></td><td>Stable</td><td><a href="https://github.com/hotio/duplicacy/commit/df8ab1b74d1571923611659ba57cdbf095ef237f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/duplicacy/actions/runs/53117783079" target="_blank">2027-01-01 09:13:19</a></td></tr>
<tr><td><div id="tag9530" onclick="CopyToClipboard('tag9530');return false;" class="tag-decoration">testing</div><div id="tag26849" onclick="CopyToClipboard('tag26849');return false;" class="tag-decoration">testing-d767150</div><div id="tag17276" onclick="CopyToClipboard('tag17276');return false;" class="tag-decoration">testing-1.8.3</div><div id="tag25889" onclick="CopyToClipboard('tag25889');return false;" class="tag-decoration">testing-v1</div><div id="tag14308" onclick="CopyToClipboard('tag14308');return false;" class="tag-decoration">testing-v1.8</div><div id="tag22880" onclick="CopyToClipboard('tag22880');return false;" class="tag-decoration">testing-v1.8.3</div></td><td>Latest</td><td><a href="https://github.com/hotio/duplicacy/commit/d767150d49836dd532776365d21ad6182dfae1ea" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/duplicacy/actions/runs/53117772772" target="_blank">2027-01-01 09:13:13</a></td></tr>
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
