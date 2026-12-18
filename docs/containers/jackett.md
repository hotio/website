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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag26263" onclick="CopyToClipboard('tag26263');return false;" class="tag-decoration">release</div><div id="tag30695" onclick="CopyToClipboard('tag30695');return false;" class="tag-decoration">release-0552f55</div><div id="tag854" onclick="CopyToClipboard('tag854');return false;" class="tag-decoration">release-0.25.212</div><div id="tag26123" onclick="CopyToClipboard('tag26123');return false;" class="tag-decoration">release-v0</div><div id="tag2472" onclick="CopyToClipboard('tag2472');return false;" class="tag-decoration">release-v0.25</div><div id="tag8249" onclick="CopyToClipboard('tag8249');return false;" class="tag-decoration">release-v0.25.212</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/0552f5573efa04ba0e30c9d431f0e98aa1097a3f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/50249179198" target="_blank">2026-12-18 07:34:02</a></td></tr>
<tr><td><div id="tag2316" onclick="CopyToClipboard('tag2316');return false;" class="tag-decoration">testing</div><div id="tag20572" onclick="CopyToClipboard('tag20572');return false;" class="tag-decoration">testing-756c83f</div><div id="tag30957" onclick="CopyToClipboard('tag30957');return false;" class="tag-decoration">testing-0.25.212</div><div id="tag22031" onclick="CopyToClipboard('tag22031');return false;" class="tag-decoration">testing-v0</div><div id="tag14231" onclick="CopyToClipboard('tag14231');return false;" class="tag-decoration">testing-v0.25</div><div id="tag27137" onclick="CopyToClipboard('tag27137');return false;" class="tag-decoration">testing-v0.25.212</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/756c83facf8c6126112e84997fe5953a56a11dcc" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/50370814073" target="_blank">2026-12-18 19:23:28</a></td></tr>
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
