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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag26570" onclick="CopyToClipboard('tag26570');return false;" class="tag-decoration">release</div><div id="tag384" onclick="CopyToClipboard('tag384');return false;" class="tag-decoration">release-bde9448</div><div id="tag2687" onclick="CopyToClipboard('tag2687');return false;" class="tag-decoration">release-0.25.242</div><div id="tag22728" onclick="CopyToClipboard('tag22728');return false;" class="tag-decoration">release-v0</div><div id="tag21675" onclick="CopyToClipboard('tag21675');return false;" class="tag-decoration">release-v0.25</div><div id="tag20102" onclick="CopyToClipboard('tag20102');return false;" class="tag-decoration">release-v0.25.242</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/bde9448690d14796f5b22e59c76301df636a2808" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/51008575405" target="_blank">2026-12-22 08:15:44</a></td></tr>
<tr><td><div id="tag10671" onclick="CopyToClipboard('tag10671');return false;" class="tag-decoration">testing</div><div id="tag17617" onclick="CopyToClipboard('tag17617');return false;" class="tag-decoration">testing-3e3cf5e</div><div id="tag32523" onclick="CopyToClipboard('tag32523');return false;" class="tag-decoration">testing-0.25.257</div><div id="tag3665" onclick="CopyToClipboard('tag3665');return false;" class="tag-decoration">testing-v0</div><div id="tag18033" onclick="CopyToClipboard('tag18033');return false;" class="tag-decoration">testing-v0.25</div><div id="tag14074" onclick="CopyToClipboard('tag14074');return false;" class="tag-decoration">testing-v0.25.257</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/3e3cf5e63be83c6d9311255c039c7244fe72f008" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/51282588080" target="_blank">2026-12-23 08:05:25</a></td></tr>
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
