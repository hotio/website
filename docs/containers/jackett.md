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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag30635" onclick="CopyToClipboard('tag30635');return false;" class="tag-decoration">release</div><div id="tag23872" onclick="CopyToClipboard('tag23872');return false;" class="tag-decoration">release-4409dd4</div><div id="tag10443" onclick="CopyToClipboard('tag10443');return false;" class="tag-decoration">release-0.25.136</div><div id="tag26500" onclick="CopyToClipboard('tag26500');return false;" class="tag-decoration">release-v0</div><div id="tag21022" onclick="CopyToClipboard('tag21022');return false;" class="tag-decoration">release-v0.25</div><div id="tag24397" onclick="CopyToClipboard('tag24397');return false;" class="tag-decoration">release-v0.25.136</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/4409dd41c5795627a46330d5ba4f5d71f3af3af3" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/48766407936" target="_blank">2026-12-11 10:43:42</a></td></tr>
<tr><td><div id="tag32332" onclick="CopyToClipboard('tag32332');return false;" class="tag-decoration">testing</div><div id="tag21861" onclick="CopyToClipboard('tag21861');return false;" class="tag-decoration">testing-ef5b36b</div><div id="tag8637" onclick="CopyToClipboard('tag8637');return false;" class="tag-decoration">testing-0.25.136</div><div id="tag12224" onclick="CopyToClipboard('tag12224');return false;" class="tag-decoration">testing-v0</div><div id="tag17844" onclick="CopyToClipboard('tag17844');return false;" class="tag-decoration">testing-v0.25</div><div id="tag24923" onclick="CopyToClipboard('tag24923');return false;" class="tag-decoration">testing-v0.25.136</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/ef5b36b54b7c75a51e0a928a8d729001aa48d178" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/48766403824" target="_blank">2026-12-11 10:43:40</a></td></tr>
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
