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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag24283" onclick="CopyToClipboard('tag24283');return false;" class="tag-decoration">release</div><div id="tag769" onclick="CopyToClipboard('tag769');return false;" class="tag-decoration">release-223ae0f</div><div id="tag13273" onclick="CopyToClipboard('tag13273');return false;" class="tag-decoration">release-0.25.77</div><div id="tag19234" onclick="CopyToClipboard('tag19234');return false;" class="tag-decoration">release-v0</div><div id="tag17842" onclick="CopyToClipboard('tag17842');return false;" class="tag-decoration">release-v0.25</div><div id="tag20994" onclick="CopyToClipboard('tag20994');return false;" class="tag-decoration">release-v0.25.77</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/223ae0f7a136e34887b48b1e47ce0f471589a482" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/46877489346" target="_blank">2026-12-02 12:04:36</a></td></tr>
<tr><td><div id="tag8540" onclick="CopyToClipboard('tag8540');return false;" class="tag-decoration">testing</div><div id="tag10209" onclick="CopyToClipboard('tag10209');return false;" class="tag-decoration">testing-e5db23b</div><div id="tag20314" onclick="CopyToClipboard('tag20314');return false;" class="tag-decoration">testing-0.25.84</div><div id="tag3043" onclick="CopyToClipboard('tag3043');return false;" class="tag-decoration">testing-v0</div><div id="tag10151" onclick="CopyToClipboard('tag10151');return false;" class="tag-decoration">testing-v0.25</div><div id="tag8189" onclick="CopyToClipboard('tag8189');return false;" class="tag-decoration">testing-v0.25.84</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/e5db23b625cc7f0c053422e34bb50fa6d9612f21" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/47138408092" target="_blank">2026-12-03 15:25:35</a></td></tr>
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
