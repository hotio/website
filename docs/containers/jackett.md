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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag29538" onclick="CopyToClipboard('tag29538');return false;" class="tag-decoration">release</div><div id="tag3918" onclick="CopyToClipboard('tag3918');return false;" class="tag-decoration">release-bc56cea</div><div id="tag6648" onclick="CopyToClipboard('tag6648');return false;" class="tag-decoration">release-0.25.212</div><div id="tag12409" onclick="CopyToClipboard('tag12409');return false;" class="tag-decoration">release-v0</div><div id="tag22417" onclick="CopyToClipboard('tag22417');return false;" class="tag-decoration">release-v0.25</div><div id="tag20028" onclick="CopyToClipboard('tag20028');return false;" class="tag-decoration">release-v0.25.212</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/bc56cea952ee6a77cefc18938e13132bf672424a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/50370818707" target="_blank">2026-12-18 19:23:30</a></td></tr>
<tr><td><div id="tag28117" onclick="CopyToClipboard('tag28117');return false;" class="tag-decoration">testing</div><div id="tag2252" onclick="CopyToClipboard('tag2252');return false;" class="tag-decoration">testing-210fa3b</div><div id="tag26584" onclick="CopyToClipboard('tag26584');return false;" class="tag-decoration">testing-0.25.221</div><div id="tag13946" onclick="CopyToClipboard('tag13946');return false;" class="tag-decoration">testing-v0</div><div id="tag30341" onclick="CopyToClipboard('tag30341');return false;" class="tag-decoration">testing-v0.25</div><div id="tag1643" onclick="CopyToClipboard('tag1643');return false;" class="tag-decoration">testing-v0.25.221</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/210fa3b86d4434d94a0fe3461cd2052e039504d3" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/50472429801" target="_blank">2026-12-19 09:45:53</a></td></tr>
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
