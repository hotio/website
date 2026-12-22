---
hide:
  - toc
title: hotio/jackett
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/jackett){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/jackett){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/jackett/jackett){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag6322" onclick="CopyToClipboard('tag6322');return false;" class="tag-decoration">release</div><div id="tag1631" onclick="CopyToClipboard('tag1631');return false;" class="tag-decoration">release-bee7815</div><div id="tag30794" onclick="CopyToClipboard('tag30794');return false;" class="tag-decoration">release-0.25.232</div><div id="tag29572" onclick="CopyToClipboard('tag29572');return false;" class="tag-decoration">release-v0</div><div id="tag21043" onclick="CopyToClipboard('tag21043');return false;" class="tag-decoration">release-v0.25</div><div id="tag28635" onclick="CopyToClipboard('tag28635');return false;" class="tag-decoration">release-v0.25.232</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/bee7815ce2b77254fd6f8392c7ca3559f7f40aa6" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/50941603362" target="_blank">2026-12-22 01:07:24</a></td></tr>
<tr><td><div id="tag15022" onclick="CopyToClipboard('tag15022');return false;" class="tag-decoration">testing</div><div id="tag19710" onclick="CopyToClipboard('tag19710');return false;" class="tag-decoration">testing-fd379ce</div><div id="tag9627" onclick="CopyToClipboard('tag9627');return false;" class="tag-decoration">testing-0.25.242</div><div id="tag19155" onclick="CopyToClipboard('tag19155');return false;" class="tag-decoration">testing-v0</div><div id="tag13482" onclick="CopyToClipboard('tag13482');return false;" class="tag-decoration">testing-v0.25</div><div id="tag1817" onclick="CopyToClipboard('tag1817');return false;" class="tag-decoration">testing-v0.25.242</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/fd379ce2c82fb68941b59b5d16351f4da2ff9250" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/51008614915" target="_blank">2026-12-22 08:15:57</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="jackett" \
        -p 9117:9117 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9117/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/jackett
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      jackett:
        container_name: jackett
        image: ghcr.io/hotio/jackett
        ports:
          - "9117:9117"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9117/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
