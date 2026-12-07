---
hide:
  - toc
title: hotio/stash
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/stash){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/stash){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/stashapp/stash){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag18818" onclick="CopyToClipboard('tag18818');return false;" class="tag-decoration">nightly</div><div id="tag21558" onclick="CopyToClipboard('tag21558');return false;" class="tag-decoration">nightly-b7673f0</div><div id="tag25891" onclick="CopyToClipboard('tag25891');return false;" class="tag-decoration">nightly-8777c0beed0605b4620341fb9de9a6467132f1b3</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/b7673f00c77990b17a0cbee280f3ba5df75c21f4" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/stash/actions/runs/47841039650" target="_blank">2026-12-07 14:22:03</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag12760" onclick="CopyToClipboard('tag12760');return false;" class="tag-decoration">release</div><div id="tag22953" onclick="CopyToClipboard('tag22953');return false;" class="tag-decoration">release-23d351a</div><div id="tag2522" onclick="CopyToClipboard('tag2522');return false;" class="tag-decoration">release-0.32.0</div><div id="tag10323" onclick="CopyToClipboard('tag10323');return false;" class="tag-decoration">release-v0</div><div id="tag10517" onclick="CopyToClipboard('tag10517');return false;" class="tag-decoration">release-v0.32</div><div id="tag619" onclick="CopyToClipboard('tag619');return false;" class="tag-decoration">release-v0.32.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/23d351a73ead74e1ca24832029a6eb5a8fad6256" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/stash/actions/runs/47841013205" target="_blank">2026-12-07 14:21:55</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="stash" \
        -p 9999:9999 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9999/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/stash
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      stash:
        container_name: stash
        image: ghcr.io/hotio/stash
        ports:
          - "9999:9999"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9999/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
