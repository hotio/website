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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag29487" onclick="CopyToClipboard('tag29487');return false;" class="tag-decoration">release</div><div id="tag15833" onclick="CopyToClipboard('tag15833');return false;" class="tag-decoration">release-8d603eb</div><div id="tag5538" onclick="CopyToClipboard('tag5538');return false;" class="tag-decoration">release-0.25.204</div><div id="tag28297" onclick="CopyToClipboard('tag28297');return false;" class="tag-decoration">release-v0</div><div id="tag732" onclick="CopyToClipboard('tag732');return false;" class="tag-decoration">release-v0.25</div><div id="tag19985" onclick="CopyToClipboard('tag19985');return false;" class="tag-decoration">release-v0.25.204</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/8d603eb65c7c1bbeaa46311576e8cda76cb9ab66" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/50198270375" target="_blank">2026-12-18 01:06:16</a></td></tr>
<tr><td><div id="tag22728" onclick="CopyToClipboard('tag22728');return false;" class="tag-decoration">testing</div><div id="tag12915" onclick="CopyToClipboard('tag12915');return false;" class="tag-decoration">testing-e93e875</div><div id="tag7243" onclick="CopyToClipboard('tag7243');return false;" class="tag-decoration">testing-0.25.204</div><div id="tag17098" onclick="CopyToClipboard('tag17098');return false;" class="tag-decoration">testing-v0</div><div id="tag3983" onclick="CopyToClipboard('tag3983');return false;" class="tag-decoration">testing-v0.25</div><div id="tag24184" onclick="CopyToClipboard('tag24184');return false;" class="tag-decoration">testing-v0.25.204</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/e93e8751467098a1b48cafe2b8406d8cb2a1e8ad" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/50198311355" target="_blank">2026-12-18 01:06:34</a></td></tr>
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
