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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag20398" onclick="CopyToClipboard('tag20398');return false;" class="tag-decoration">release</div><div id="tag28900" onclick="CopyToClipboard('tag28900');return false;" class="tag-decoration">release-bde9448</div><div id="tag24831" onclick="CopyToClipboard('tag24831');return false;" class="tag-decoration">release-0.25.242</div><div id="tag3225" onclick="CopyToClipboard('tag3225');return false;" class="tag-decoration">release-v0</div><div id="tag14105" onclick="CopyToClipboard('tag14105');return false;" class="tag-decoration">release-v0.25</div><div id="tag17607" onclick="CopyToClipboard('tag17607');return false;" class="tag-decoration">release-v0.25.242</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/bde9448690d14796f5b22e59c76301df636a2808" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/51008575405" target="_blank">2026-12-22 08:15:44</a></td></tr>
<tr><td><div id="tag20956" onclick="CopyToClipboard('tag20956');return false;" class="tag-decoration">testing</div><div id="tag267" onclick="CopyToClipboard('tag267');return false;" class="tag-decoration">testing-fd379ce</div><div id="tag3952" onclick="CopyToClipboard('tag3952');return false;" class="tag-decoration">testing-0.25.242</div><div id="tag32168" onclick="CopyToClipboard('tag32168');return false;" class="tag-decoration">testing-v0</div><div id="tag5460" onclick="CopyToClipboard('tag5460');return false;" class="tag-decoration">testing-v0.25</div><div id="tag5168" onclick="CopyToClipboard('tag5168');return false;" class="tag-decoration">testing-v0.25.242</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/fd379ce2c82fb68941b59b5d16351f4da2ff9250" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/51008614915" target="_blank">2026-12-22 08:15:57</a></td></tr>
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
