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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag15784" onclick="CopyToClipboard('tag15784');return false;" class="tag-decoration">release</div><div id="tag13889" onclick="CopyToClipboard('tag13889');return false;" class="tag-decoration">release-55cce54</div><div id="tag16024" onclick="CopyToClipboard('tag16024');return false;" class="tag-decoration">release-0.25.221</div><div id="tag16727" onclick="CopyToClipboard('tag16727');return false;" class="tag-decoration">release-v0</div><div id="tag14815" onclick="CopyToClipboard('tag14815');return false;" class="tag-decoration">release-v0.25</div><div id="tag6987" onclick="CopyToClipboard('tag6987');return false;" class="tag-decoration">release-v0.25.221</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/55cce54479ed69c8bc5d062022126954119ed171" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/50472429124" target="_blank">2026-12-19 09:45:52</a></td></tr>
<tr><td><div id="tag30091" onclick="CopyToClipboard('tag30091');return false;" class="tag-decoration">testing</div><div id="tag9595" onclick="CopyToClipboard('tag9595');return false;" class="tag-decoration">testing-8e3ae91</div><div id="tag3036" onclick="CopyToClipboard('tag3036');return false;" class="tag-decoration">testing-0.25.225</div><div id="tag7866" onclick="CopyToClipboard('tag7866');return false;" class="tag-decoration">testing-v0</div><div id="tag2476" onclick="CopyToClipboard('tag2476');return false;" class="tag-decoration">testing-v0.25</div><div id="tag3459" onclick="CopyToClipboard('tag3459');return false;" class="tag-decoration">testing-v0.25.225</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/8e3ae91d436d6cb72985b7c84b7474d6a009ba0e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/50596286768" target="_blank">2026-12-20 07:25:15</a></td></tr>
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
