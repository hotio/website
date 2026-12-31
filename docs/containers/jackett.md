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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag11545" onclick="CopyToClipboard('tag11545');return false;" class="tag-decoration">release</div><div id="tag283" onclick="CopyToClipboard('tag283');return false;" class="tag-decoration">release-187b420</div><div id="tag6412" onclick="CopyToClipboard('tag6412');return false;" class="tag-decoration">release-0.25.388</div><div id="tag3184" onclick="CopyToClipboard('tag3184');return false;" class="tag-decoration">release-v0</div><div id="tag21791" onclick="CopyToClipboard('tag21791');return false;" class="tag-decoration">release-v0.25</div><div id="tag31722" onclick="CopyToClipboard('tag31722');return false;" class="tag-decoration">release-v0.25.388</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/187b4205d6871be0e94c8731d7e1d31bd1aa925c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/52958968928" target="_blank">2026-12-31 11:47:06</a></td></tr>
<tr><td><div id="tag5581" onclick="CopyToClipboard('tag5581');return false;" class="tag-decoration">testing</div><div id="tag31632" onclick="CopyToClipboard('tag31632');return false;" class="tag-decoration">testing-375bfec</div><div id="tag18019" onclick="CopyToClipboard('tag18019');return false;" class="tag-decoration">testing-0.25.388</div><div id="tag30115" onclick="CopyToClipboard('tag30115');return false;" class="tag-decoration">testing-v0</div><div id="tag22420" onclick="CopyToClipboard('tag22420');return false;" class="tag-decoration">testing-v0.25</div><div id="tag21166" onclick="CopyToClipboard('tag21166');return false;" class="tag-decoration">testing-v0.25.388</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/375bfecf95b28613587ccf3712d8b53553feab27" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/52958966748" target="_blank">2026-12-31 11:47:04</a></td></tr>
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
