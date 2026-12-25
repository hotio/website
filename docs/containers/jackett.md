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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag3751" onclick="CopyToClipboard('tag3751');return false;" class="tag-decoration">release</div><div id="tag6545" onclick="CopyToClipboard('tag6545');return false;" class="tag-decoration">release-422aed6</div><div id="tag18581" onclick="CopyToClipboard('tag18581');return false;" class="tag-decoration">release-0.25.273</div><div id="tag28397" onclick="CopyToClipboard('tag28397');return false;" class="tag-decoration">release-v0</div><div id="tag2801" onclick="CopyToClipboard('tag2801');return false;" class="tag-decoration">release-v0.25</div><div id="tag9760" onclick="CopyToClipboard('tag9760');return false;" class="tag-decoration">release-v0.25.273</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/422aed668abb5467e7f8074a7b68dbb239457b43" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/51757806075" target="_blank">2026-12-25 08:47:33</a></td></tr>
<tr><td><div id="tag23106" onclick="CopyToClipboard('tag23106');return false;" class="tag-decoration">testing</div><div id="tag12114" onclick="CopyToClipboard('tag12114');return false;" class="tag-decoration">testing-2c54a70</div><div id="tag15991" onclick="CopyToClipboard('tag15991');return false;" class="tag-decoration">testing-0.25.267</div><div id="tag24304" onclick="CopyToClipboard('tag24304');return false;" class="tag-decoration">testing-v0</div><div id="tag19589" onclick="CopyToClipboard('tag19589');return false;" class="tag-decoration">testing-v0.25</div><div id="tag11823" onclick="CopyToClipboard('tag11823');return false;" class="tag-decoration">testing-v0.25.267</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/2c54a70ef46e24c6389c403a7e19eea3907209ad" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/51557827610" target="_blank">2026-12-24 09:41:05</a></td></tr>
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
