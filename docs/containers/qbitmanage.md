---
hide:
  - toc
title: hotio/qbitmanage
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/qbitmanage){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/qbitmanage){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/StuffAnThings/qbit_manage){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag30033" onclick="CopyToClipboard('tag30033');return false;" class="tag-decoration">nightly</div><div id="tag22349" onclick="CopyToClipboard('tag22349');return false;" class="tag-decoration">nightly-e0175a3</div><div id="tag12232" onclick="CopyToClipboard('tag12232');return false;" class="tag-decoration">nightly-28776f444715ed400eccca54b4ea0c5e668dc359</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/qbitmanage/commit/e0175a3f07d854d53dc669d9d6a711fc1c3edaee" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/49934302016" target="_blank">2026-12-16 23:43:02</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag14945" onclick="CopyToClipboard('tag14945');return false;" class="tag-decoration">release</div><div id="tag103" onclick="CopyToClipboard('tag103');return false;" class="tag-decoration">release-ee62b9b</div><div id="tag25429" onclick="CopyToClipboard('tag25429');return false;" class="tag-decoration">release-5.0.0</div><div id="tag15310" onclick="CopyToClipboard('tag15310');return false;" class="tag-decoration">release-v5</div><div id="tag13178" onclick="CopyToClipboard('tag13178');return false;" class="tag-decoration">release-v5.0</div><div id="tag17484" onclick="CopyToClipboard('tag17484');return false;" class="tag-decoration">release-v5.0.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/qbitmanage/commit/ee62b9beab6e8fac1119b6fceee955d84484dbbc" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/49862986179" target="_blank">2026-12-16 17:44:42</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="qbitmanage" \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="8080/tcp" \ #(3)!
        -e ARGS="" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/qbitmanage
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      qbitmanage:
        container_name: qbitmanage
        image: ghcr.io/hotio/qbitmanage
        ports:
          - "8080:8080"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8080/tcp #(3)!
          - ARGS
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
